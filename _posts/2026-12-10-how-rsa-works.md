---
title: How RSA works
author: rosolver190
date: 2026-12-10 15:00:00 +08:00
categories: [Cybersecurity, Crypto]
tags: [rsa]
render_with_liquid: false
math: true
---
This post aims to introduce RSA as a way to kickstart this blogspot website.

RSA (Rivest–Shamir–Adleman) is a fundamental encryption algorithm commonly used by many secure systems. The security of RSA lies on how hard it is to factorize two very, very large primes. In this article, I aim to introduce this algorithm and the mathematical ideas behind RSA.

### Security of RSA

RSA-2048 was initially a commonly used system consisting of N being 2048 bits long. For some pre-context, one must factorize N into two primes (commonly) in order to crack RSA. However, NIST has decided to deprecate RSA by 2030 and disallow RSA-2048 by 2035. It is replaced with a more secure N of 3072 bits long.

### Math Ideas behind RSA

- The totient function ($$\phi(n)$$)

   - A number has prime factors. E.g. 30 = 2 x 3 x 5. We aim to count all the numbers below n which are coprime to n i.e. gcd(a,n) = 1, where a is the number. However, the proof will not be demonstrated here.
   - In sage, one can do totient(n).

### Core idea of RSA

Before getting into RSA, I would like to clarify some doubts that some beginners might have about RSA. When doing RSA, we use mathematical operations such as m^e, etc. However, messages themselves are strings, not numbers. Then how do we even do RSA? Well, when given a data type, like a string, we normally convert it to integers. For instance, in CTFs involving RSA challenges, the message would normally be turned using the bytes_to_long() function as given by the pycryptodome library.

The key idea of RSA involves Euler's theorem.

Eulers theorem states that:

$$a^{\varphi(n)} \equiv 1 \pmod{n}$$

where $$\gcd(a,n) = 1$$.

If we have numbers e, $$a^{e}$$ , and we can find a number d such that $$ed \equiv 1 \pmod{\varphi(n)}$$, then we could do the below operation for a huge range of a:

$$a^{ed} \equiv a^{k\varphi(n)+1}$$

since $$ed \equiv 1 \pmod{\varphi(n)}$$.

> Note that d is the inverse of e mod n. That way, we could define some $$d = e^{-1} \pmod{\varphi(n)}$$. This can be done in python using d = pow(e,-1,totient(n)). This also means that **an inverse of e must exist in order to decrypt the ciphertext**.

By Euler's theorem,

$$a^{k\varphi(n)+1} \equiv a^{k\varphi(n)+1} \equiv \left(a^{\varphi(n)}\right)^k * a \pmod{n} = a \pmod{n}.$$

That way, by finding out d, we would be able to effectively recover a.

What if a is the ciphertext or the plaintext? That way, we can switch between encryption and decryption. 

Notice that while doing RSA, it is essential for $$\varphi(n)$$ to be found in order to recover d. In order to find $$\varphi(n)$$, we would need to factorize N first. If N is made out of very, very large primes, it would be almost impossible to factorize N to find $$\varphi(n)$$. This is also a reason why $$\varphi(n)$$ is secure. However, if there are subsequent breakthroughs in mathematics, it might be possible to factorize N itself in the future regardless of size/more efficiently.

### Algorithm of RSA

Let p,q be two prime numbers which are 1024 bits long i.e.

$$ 
2^{1024} \leq p,q \leq 2^{1025}
$$

Set an exponent, e, for our RSA. Let N = p * q. $$(N,e)$$ is our **public key**. Let's say we want to decrypt $$c = N^{e}$$ (the ciphertext). c has been converted into a number by some algorithm.

We would do these operations:
1. Since we know p,q, we find $$\varphi(n)$$ via doing $$\varphi(n) = (p-1) * (q-1)$$.
2. Find the inverse of e, d, such that $$ed = 1 \pmod{\varphi(n)}$$. $$(N,d)$$ would be our **private key**.
3. Find the original message, $$m = c^{d} \pmod{n}$$.
4. Convert it back to the original text.

On the other hand, encryption works via $$c = m^{e}$$. This would also require us to turn m into a number before encrypting the message.

### Conclusion

RSA is an asymmetric cipher which requires a public key and private key in order to faciliate both encryption and decryption. There are some methods that allow us to recover N using purposefully weak p,q,e,N,d etc... However, details to these attacks would not be elaborated thoroughly here. For RSA CTF challenges, readers can also view picoCTF (Cylab Security Academy) to practice their fundamentals. 


