_Attendees: Anthony Austin,
Jared Aurentz, Toby Driscoll (Delaware), Behnam Hashemi, Mohsin Javed,
Hadrien Montanelli, Mikael Slevinsky, Nick Trefethen, Kuan Xu._

### 0. DEACTIVATION OF EPSLEVEL 

Today's meeting was devoted to a discussion 
of the project of deactivating
`epsLevel`, which is being undertaken in the branch
`feature-prescribed-eps`.  The four main people carrying
this forward are Aurentz, Hashemi, Trefethen and Xu.

### 1. BACKGROUND AND MOTIVATION

For background, see 
`discussion_documents/20-epslevel_proposal.pdf`
in the dropbox folder.  The idea of `epsLevel` is that
each chebfun should "know how accurate it is", but as described
in that discussion document, we have not been able to achieve
this in a sufficiently reliable way to enhance our computations.  

The proposal accordingly is to revert to Chebfun's original notion
that a chebfun "does not know how accurate it is",
any more than a floating-point number knows how accurate it is.

### 2. EXPLORATORY BRANCH `feature-prescribed-epslevel`

As described in the pdf file just mentioned, Aurentz has
created a branch called
`feature-prescribed-eps` in which just a few lines of code have been added
with the following effect.
If you type `v5`, you're in standard Chebfun v5 mode.
If you type `v5b`, you're in the exploratory new
mode in which `epsLevel` is never changed from
the fixed value of `eps`, i.e., machine epsilon.
In this mode, no value of `epsLevel` is printed by
`disp`, and no dashed line corresponding to
`epsLevel` is plotted by `plotcoeffs`.

### 3. BEHAVIOUR IN THE NEW BRANCH

So far, we are not aware of any matters of substance that fail
when `epsLevel` is turned off like this.  This is perhaps not surprising,
as we are not aware that anyone has used the `epsLevel` feature to
do anything of substance!  In particular, we are not aware of problems
in Examples/Guide/ATAP, though further exploration of those will be
needed.

Many tests, however, fail when `epsLevel` is turned off, about 
133 of them,
approximately as follows (precise numbers may vary by machine): 

`chebfun`: 59  
`trigtech`: 18  
`chebtech`: 13  
`singfun`: 11  
`unbndfun`: 9  
`bndfun`: 8  
`classicfun`: 9  
`misc`: 4  
`cheb`: 1  
`chebop`: 1

### 4. FIXING THE TESTS ONE BY ONE

We have started the process of going through these tests one
by one.
If any serious
issues come up, this will require discussion.
So far, none have, and we have been modifying those tests
that fail in `v5b` mode due to relying on a chebfun's estimate
of how accurate it is.
First Aurentz/Hashemi/Trefethen/Xu did this for `chebtech` and `trigtech`.
Then in today's meeting the group looked at a few further tests.
To modify a test,
we loosen a tolerance by a few orders of magnitude and insert
this comment:
```
    % tolerance loosened in epslevel-dependent test
```
The Chebfun tests are quite a grab-bag, and neither before nor
after these modifications do they encompass any very satisfactory
estimates of how accurate a chebfun computation will be.  Indeed it
seems that in practice we are often checking "sanity" more than
"accuracy".

### 5. PLAN FOR THE NEXT WEEK

Here's the current scenario, subject to change depending on what
comes up.  Aurentz/Hashemi/Trefethen/Xu will look at further
tests with the idea of getting all tests to work by
next Wednesday's meeting, assuming nothing too startling turns up.
If this is successful, we would then
have a branch that behaves as if there is no `epsLevel`.  

### 6. PLAN FOR THE NEXT MONTH

If all this works smoothly, there is then the prospect of modifying
the branch `feature-prescribed-eps` so that it can be merged into
development.  To do this, we would eliminate the `v5/v5b` toggle (and
the associated global variable `myeps`): everything would effectively become
`v5b` mode, i.e., `epsLevel` still present but completely deactivated.
Only a few dozen lines of code will be involved in this change, apart from
a few hundred lines of codes in the tests.  So code review should not
be too daunting.  

If all looks good, we will then merge into development.

### 7. PLAN FOR THE NEXT YEAR

If all this works as hoped, it would then be logically possible to
further modify the code so as to actually eliminate `epsLevel` rather
than just deactivate it.  However, the current mood is against that.
Several of us feel uneasy, suspecting that one day we might find a way
to make `epsLevel` really work.  (The Bornemann/Hale proposal for
this involves retaining a "tail of noise" in each chebfun.)  The
current feeling is that if we leave `epsLevel` in the code, even
though deactivated, it puts us in a relatively strong position if one
day we want to bring it back.

Quite apart from whether we remove `epsLevel` from the code, there
will be follow-on investigations of the constructor and `simplify`.
For a start on this see 
`discussion_documents/14-constructorOct30_2014.pdf` in the dropbox, though
there have been further developments since then.

### 8. NEXT MEETING

Next Wednesday, 8 April, at 3:15 BST.
