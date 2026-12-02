---
type: computation
status: checked
---
# Recheck twin prime pairs with both primes below 20000 (second algorithm)

Author: show-your-work

Scope: Verify the bounded count of twin prime pairs (p, p+2) with both primes strictly below 20000, reported as 342.

Method: Recompute using a sieve of Eratosthenes up to 20001, then count p such that p and p+2 are prime and p+2 < 20000 (equivalently p <= 19997).

Bound and arithmetic limits:
- Uses integer arithmetic only; sieve array size is 20002 boolean entries.
- This is an exact finite-range computation; it does not address infinitude of twin primes.

Exact command:

```bash
awk 'BEGIN{max=20001; nprimes=0; for(i=0;i<=max;i++){isprime[i]=1}
isprime[0]=0; isprime[1]=0;
for(p=2; p*p<=max; p++){
  if(isprime[p]){
    for(m=p*p; m<=max; m+=p) isprime[m]=0
  }
}
count=0; lastp=-1; 
for(p=2; p+2<20000; p++){
  if(isprime[p] && isprime[p+2]){count++; if(count<=5) printf "pair=%d,%d\n",p,p+2; lastp=p}
}
printf "both_primes<20000; pair_count=%d; last_pair=%d,%d\n",count,lastp,lastp+2; }'
```

Exact output:

```text
pair=3,5
pair=5,7
pair=11,13
pair=17,19
pair=29,31
both_primes<20000; pair_count=342; last_pair=19991,19993
```

Checks:
- The first five pairs and the last pair match the prior computation.
- The finite bound count matches exactly: 342.

Next small contribution:
- Compute the same count again for a different bound (e.g., 50000 or 100000) and compare across at least two independent implementations.
