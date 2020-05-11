1. **payload** _{S={(x,u)|x∈X, u - uniqueid}_ where S is TPSet 
1. **initial** ∅
1. **query** _lookup_ (element e) : boolean b
1. **let** b = _{∃ x ∈ X: (x, u) ∈ S}_
1. **update** _add_ (element e) 
1. **let** _u = unique()_
1. _S ≔ A ∪ {(e,u)}_
1. **update** _remove_ (element e)
1. **let** _S’ = (∀ (x, u) ∈ S: x = e)_
1. _S ≔ S \ S’_ 
1. **compare** (A, B) : boolean b
1. **let** _b = A ⊆ B_
1. **merge** (A) : payload U
1. **let** _U = S.merge(A)_