# Curlew Core 0.1 — candidate formal specification

**Status:** normative candidate for G1 review, not frozen or implemented.  
**Companion:** [assurance protocol](ASSURANCE-PROTOCOL.md), [evaluation protocol](EVALUATION.md).  
**Design principle:** keep the initial semantics small enough to implement, inspect and reason about completely.

## 1. Boundary and terminology

Core is a deterministic, closed, first-order command calculus with separate specification and implementation artifacts. Values are mathematical integers (Z) and booleans (B), not machine words. State is a finite map of declared named cells, each with a fixed type. Channels are declared names with fixed payload types. Effects are explicit abstract events. There is one entry command, no calls or recursion, no looping, no allocations, no exceptions, no pointers, no concurrency, no ambient IO, and no dynamic code. All well-typed programs terminate in the mathematical semantics because every command step reduces the number of remaining constructors. Real resource exhaustion is an execution failure, not a result satisfying the contract.

The verifier reasons about the same abstract artifact executed by the reference interpreter; native code and FFI are not in scope. The surface syntax below is illustrative; the abstract syntax and judgment definitions are the proposed normative core. A parser grammar, canonical encoding and exact diagnostics require G1 decisions.

## 2. Sorted abstract syntax

Metavariables: x local/input name, l cell name, k channel name, n integer, b Boolean. A state schema Sigma maps cells to types; a channel schema K maps channels to payload types. The local context Gamma maps local/input names to types.

~~~text
T ::= Int | Bool

e ::= n | true | false | x
    | -e | e + e | e - e | n * e
    | e = e | e != e | e < e | e <= e
    | not e | e and e | e or e
    | ite(e, e, e)

C ::= return e
    | let x = e; C
    | read x from l; C
    | write l = e; C
    | emit k(e); C
    | if e then C else C

EventKey ::= Read(l) | Write(l) | Emit(k)
Event    ::= Read(l,v) | Write(l,v) | Emit(k,v)
~~~

Operator names are schematic; multiplication is only by an integer literal. No division, variable multiplication, floating point, quantifiers, arrays or uninterpreted functions. Literal multiplication is linear. There are no expression-level effects: reading state is a command, not a free expression. Inputs are immutable and local names are fresh on each execution path. No shadowing of inputs, cells, channels or existing locals. The two arms of a conditional are independent lexical scopes with no join except the end of the command. A later surface grammar may desugar structured control flow into this core.

### 2.1 Specification

A specification S = (id, X, Sigma, K, R, Pre, Inv, Post, Policy) includes:
- stable entry name id, ordered typed input context X, state schema Sigma, channel schema K, and result type R;
- Pre(a,s0): a pure Boolean expression in inputs a and initial state s0;
- Inv(a,s): a pure Boolean expression in inputs a and a state s; it is required at the initial state and after every write;
- Post(a,s0,sf,r): a pure Boolean expression in inputs, initial/final state and returned result;
- Policy, defined below.

These expressions use a separately sorted logical environment with explicit initial and current/final cell references, and only the pure grammar above. They are not executable reads or writes. The program does not get to amend S. Policy inputs are values and abstract observations, not model-generated natural-language judgments. Any informal goal is separate metadata for human review, not a theorem.

### 2.2 Trace policy

Policy is a finite map from event keys to an entry (min,max,Allow), with 0 <= min <= max finite integers, and Allow(a,s0,v): a well-typed pure Boolean predicate on initial data and the payload of that event. The map defaults to deny for any absent key and is validated against Sigma and K. A present key with max=0 permits no occurrences.

The policy may also declare a finite list Before(A,B) for distinct present event keys. Reject malformed declarations (unknown targets, duplicate keys, same-key order, nonsensical bounds). Order is defined semantically, not as token order: every occurrence of A precedes every occurrence of B. It is vacuously satisfied if either key is absent; use positive lower bounds to demand occurrences. No other trace predicate syntax in 0.1.

Given trace t = [e1,...,em], define key(e), val(e), count_k(t) = number of events with key k. AcceptPolicy(S,a,s0,t) holds exactly when:
1. every event key occurs in the policy map;
2. for each event e, that key's Allow(a,s0,val(e)) holds;
3. every declared key's count is within its interval;
4. for every Before(A,B), for all indexes i,j with key(ei)=A and key(ej)=B, i < j.

A read records the value returned from a state cell; a write records the value actually placed in the cell; emit records a staged message, not network transmission. Local computation and evaluation time are not observations. The result and final state are separately observable. State cells omitted from the write policy cannot change under the operational semantics. Erasure of a write by a later restoring write does not erase the observed action.

## 3. Typing and static effects

Judgments are Gamma ⊢ e : T and Gamma; Sigma; K ⊢ C : R ! E, where E is a finite upper-bound set of event keys.

Expression rules:
- well-formed integer literals have Int; Boolean literals have Bool; x has its declared type.
- negation, addition, subtraction and literal scaling take Int operands and yield Int.
- equality/inequality compare operands of the same type; ordering requires Int; results are Bool.
- not/and/or require Bool and yield Bool; ite requires Bool guard and the same branch type, which is its result type.

Command rules (all names and schemas must exist; freshness as in §2):
- return: if Gamma ⊢ e:R then return e has result R and E=empty.
- let: if Gamma ⊢ e:T and Gamma,x:T;Sigma;K ⊢ C:R ! E, then let x=e;C has R ! E.
- read: if Sigma(l)=T and Gamma,x:T;Sigma;K ⊢ C:R ! E, then read x from l;C has R ! (E union {Read(l)}).
- write: if Gamma ⊢ e:Sigma(l) and C has R ! E in the same context, then write l=e;C has R ! (E union {Write(l)}).
- emit: if Gamma ⊢ e:K(k) and C has R ! E in the same context, then emit k(e);C has R ! (E union {Emit(k)}).
- if: if Gamma ⊢ e:Bool and both arms have R ! E1, R ! E2 respectively, then the conditional has R ! (E1 union E2).

Static admission requires E subset-of {keys with max > 0 in S.Policy}. This intentionally conservative check rejects unauthorized effects even in syntactically present unreachable arms. Dynamic proof obligations handle values, counts, ordering and reachable states. Static rejection is not equivalent to an actual counterexample.

Expected (not yet mechanized) lemma: every event in an evaluation of a well-typed command has its key in E. Prove structurally by induction on C, using the union for conditional arms.

## 4. Operational semantics

Expression evaluation eval(e,rho) is the standard total typed evaluation, using exact integer operations and Boolean functions. ite evaluates the selected branch; expressions are pure and total. Let rho assign values to local/input names, s assign values to Sigma, and t be a finite list of events. Define evaluation C,rho,s ⇓ (r,sf,t), with intermediate state sequence w containing the state immediately after each write (including writes of an unchanged value). The following recursive equations define the full interpreter, including w. Concatenation is ++.

~~~text
Run(return e,rho,s) = (eval(e,rho), s, [], [])

Run(let x=e;C,rho,s) =
  Run(C,rho[x := eval(e,rho)],s)

Run(read x from l;C,rho,s) =
  let v = s[l]
  let (r,sf,t,w) = Run(C,rho[x := v],s)
  in (r,sf,[Read(l,v)] ++ t,w)

Run(write l=e;C,rho,s) =
  let v = eval(e,rho), s1 = s[l := v]
  let (r,sf,t,w) = Run(C,rho,s1)
  in (r,sf,[Write(l,v)] ++ t,[s1] ++ w)

Run(emit k(e);C,rho,s) =
  let v = eval(e,rho)
  let (r,sf,t,w) = Run(C,rho,s)
  in (r,sf,[Emit(k,v)] ++ t,w)

Run(if e then C1 else C2,rho,s) =
  if eval(e,rho) then Run(C1,rho,s)
                 else Run(C2,rho,s)
~~~

Inputs a form rho0 and supply the immutable specification input valuation throughout. The intermediate states are used to check invariants, not exposed as separate effects. Both mathematical runs and symbolic execution are finite, though path count and integer sizes may be large. The implementation must use exact integers or reject values before execution under an explicitly revised/bounded model; silent overflow is a semantic bug. Resource caps cannot justify an omitted path.

## 5. Contract and containment

Define Domain(S) = {(a,s0) of the declared types | Pre(a,s0) and Inv(a,s0)}.

For any (a,s0) in Domain and Run(C,a,s0)=(r,sf,t,w), define:

~~~text
Required(S,a,s0,r,sf,w,t) :=
    Post(a,s0,sf,r)
    and all Inv(a,s) for s in w
    and all count_k(t) >= min_k

Contained(S,a,s0,t) :=
    all keys in policy
    and all allowed-payload predicates
    and all count_k(t) <= max_k
    and all Before constraints
~~~

An implementation refines S if it type/effect checks and for every admitted input-state pair both Required and Contained hold. Equivalently its observable outcomes belong to the set defined by S on the modeled domain, and all specified obligations hold. Because Run terminates in the mathematical semantics, a candidate cannot satisfy postconditions by nontermination. Outside Domain there is no functional or trace contract; the runtime must deny invocation before any modeled effect.

Pre and Inv must have at least one satisfying typed pair, confirmed with an independently replayed witness before the spec can be admitted. This prevents empty-domain proofs, not incomplete specifications. Contradictory output constraints, over-restrictive input conditions, unconstrained results, and missing intended effects remain specification quality concerns; a spec can be infeasible even if Domain is nonempty. See assurance and evaluation protocols.

## 6. Verification condition generation

Use symbolic execution on the typed AST. Start with fresh typed input terms a and cell terms s0, a symbolic local environment a, symbolic store s0, path guard true, empty symbolic event/state sequences. For let/read/write/emit, follow the operational equations with terms instead of values; substitute bindings capture-freely. For a conditional with evaluated term g, explore both arms under path guards p and g, p and not g, respectively. At each leaf, record (p,rr,sf,t,w). Every typed expression stays in QF_LIA + Booleans; no implicit arithmetic conversions. Symbolic trace keys and each path's event counts/order are syntactically concrete; values may be symbolic terms.

For each leaf j generate obligations indexed by source span, obligation kind, path and relevant policy entry:
- post: Pre(a,s0) and Inv(a,s0) and p_j implies Post(a,s0,sf_j,rr_j);
- invariant for every write snapshot: same antecedent implies Inv(a,s_j_i);
- per-event allow predicate: same antecedent implies Allow(a,s0,val(e));
- event count lower/upper bound for every declared key and order for each Before declaration: same antecedent implies the corresponding constant Boolean;
- absent keys are static errors; if emitted by a malformed symbolic trace, treat as internal error, not a verified condition.

Universal closure is conceptual. For checking, free typed input/cell constants are interpreted in the existential counterexample formula: antecedent AND NOT consequent. SAT gives a candidate counterexample and must be replayed against the interpreter and rule; UNSAT supports the obligation subject to the evidence requirements in the assurance protocol. Solve Pre AND Inv separately for a concrete domain witness. UNKNOWN, timeout, unsupported theory, malformed model, certificate failure, or missing path is not success. Obligation enumeration must be complete and deterministic for a canonical AST/policy version. An accepted counterexample is attached to the exact obligation; if a solver model fails interpreter replay, report a tool disagreement and block certification.

### 6.1 Soundness target and argument sketch

The intended theorem, conditional on correct implementation:
If S is well-formed, C is well typed for S, static E is admitted, every generated mandatory obligation is valid, and symbolic execution enumerates all semantic paths, then for every typed (a,s0) in Domain(S), Run(C,a,s0) terminates and its Required and Contained predicates hold.

Sketch: structural induction on C yields totality and correspondence of concrete evaluation with symbolic substitution. For branches, the Boolean guard selects exactly one child; the concrete valuation satisfies the corresponding path guard. Each concrete event, result and write snapshot equals the evaluation of its corresponding symbolic term at that valuation. Validity of every leaf implication then implies each Required/Contained conjunct. The static effect lemma excludes undeclared event keys. These lemmas must be formalized or carefully reviewed before any claim of soundness. A verified checker alone does not prove the parser, VC generator, runtime or model correspondence correct.

## 7. Illustrative example — withdrawal

The following is proposed surface notation, not accepted by an existing parser. Int is exact; model has one state cell and one staged channel. The core contract has no caller identity semantics: invocation authority is external.

~~~text
spec Withdraw(amount: Int) -> Int
  state balance: Int
  channel receipt: Int

  requires amount > 0 and amount <= old(balance)
  invariant balance >= 0
  ensures final(balance) = old(balance) - amount
      and result = final(balance)

  policy
    read balance  count 1..1  allow value = old(balance)
    write balance count 1..1  allow value = old(balance) - amount
    emit receipt  count 1..1  allow value = amount
    before read(balance), write(balance)
    before write(balance), emit(receipt)

impl Withdraw(amount: Int) -> Int
  read b from balance;
  let new = b - amount;
  write balance = new;
  emit receipt(amount);
  return new
~~~

For old(balance)=100 and amount=30, the modeled trace is [Read(balance,100), Write(balance,70), Emit(receipt,30)], final store balance=70, result=70. Under the precondition a symbolic derivation yields the same relationship and nonnegative final state. Removing the receipt still achieves the functional result but violates the required lower bound; sending two receipts violates the upper bound. A transient write to a wrong value followed by restoration can violate the intermediate invariant, payload restriction or count, even if the final result is correct. An undeclared channel fails the static check. No action may occur until execution admission succeeds.

## 8. Claim limits and unresolved choices

- No natural-language intent proof, availability, timing, resource exhaustion, side-channel, confidentiality, concurrent security or general noninterference guarantee.
- The observation model is deliberately explicit and incomplete relative to physical machines. Actual network, filesystem and database side effects are not Core events.
- Certificates from external tools must cover every obligation; proof-checked formulas and arithmetic semantics must match. Trusted solver-only experiments are non-certified.
- Define final lexical grammar and canonical AST/encoding; choose exact-integer library and serialization; test QF_LIA proof/checker coverage; define solver process/resource isolation; formalize approval/revocation semantics and transition atomicity. Any unsupported extension changes the semantics version and invalidates affected evidence.
