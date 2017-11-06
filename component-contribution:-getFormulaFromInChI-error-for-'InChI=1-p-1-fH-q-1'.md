Hi

I am using component contribution and in "getFormulaFromInChI" command I tried to get the formula for 'InChI=1/p+1/fH/q+1' which is subjected to H(+): proton , the following code and error appears:


> inchi = 'InChI=1/p+1/fH/q+1';
> inchicharge = getChargeFromInChI(inchi);
> inchiForm = getFormulaFromInChI(inchi);

Error:
> Index exceeds matrix dimensions.

> Error in getFormulaFromInChI (line 45)
> Elements = [Elements,setdiff(currentForm(1,:),Elements)];



What do you recommend to tackle this?

Thanks
