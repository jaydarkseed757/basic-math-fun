# C64 BASIC Programs

---

## 1. Pi (Nilakantha series)

Computes pi from the series 3 + 4/(2·3·4) − 4/(4·5·6) + ..., stopping when the sum no longer changes.

**Original**
```basic
10 PRINT"COMPUTING PI..."
20 K=2:P=3:S=4
30 O=P:P=P+S/(K*(K+1)*(K+2)):K=K+2:S=-S
40 IF P<>O THEN 30
50 PRINT"PI =";P
```

**Optimized.** It adds two terms per pass using `24/(X*(X+3))` and uses a fixed-count `FOR` loop.
```basic
10 PRINT"COMPUTING PI..."
20 P=3
30 FORK=2TO2050STEP4:X=K*(K+4):P=P+24/(X*(X+3)):NEXT
40 PRINT"PI =";P
```

---

## 2. Fibonacci numbers

Prints the first 15 Fibonacci numbers.

**Original**
```basic
10 REM FIBONACCI NUMNBERS
20 A=1: B=1
30 PRINT A; B;
40 FOR I=3 TO 15
50 T=A+B: A=B: B=T
60 PRINT T;
70 NEXT
```

**Optimized.** It advances two numbers per pass with no temp variable.
```basic
10 A=1:B=1:PRINT A;B;
20 FORI=1TO6:A=A+B:B=A+B:PRINTA;B;:NEXT
30 PRINTA+B;
```

---

## 3. Armstrong numbers

Finds numbers equal to the sum of their digits, each raised to the number of digits (153 = 1³+5³+3³).

**Original.** It checks every number from 1 to 9999 and uses a power table (to avoid the inaccurate `^`).
```basic
10 PRINT"ARMSTRONG NUMBERS"
20 DIM P(9,4)
30 FORD=0TO9:P(D,1)=D
40 FORK=2TO4:P(D,K)=P(D,K-1)*D:NEXTK,D
50 FORN=1TO9999
60 L=1:IFN>9THENL=2:IFN>99THENL=3:IFN>999THENL=4
70 M=N:S=0
80 R=M-10*INT(M/10):S=S+P(R,L):M=INT(M/10):IFM>0THEN80
90 IFS=NTHENPRINTN
100 NEXT
```

**Optimized.** Nested digit loops with hoisted partial sums, so it needs no division.
```basic
10 PRINT"ARMSTRONG NUMBERS"
20 DIMQ(9),F(9)
30 FORD=0TO9:Q(D)=D*D*D:F(D)=Q(D)*D:NEXT
40 FORN=1TO9:PRINTN:NEXT
50 FORA=1TO9:FORB=0TO9:SB=Q(A)+Q(B):NB=A*100+B*10
60 FORD=0TO9:IFSB+Q(D)=NB+DTHENPRINTNB+D
70 NEXTD,B,A
80 FORA=1TO9:FORB=0TO9:SB=F(A)+F(B):NB=A*1000+B*100
90 FORC=0TO9:SC=SB+F(C):NC=NB+C*10
100 FORD=0TO9:IFSC+F(D)=NC+DTHENPRINTNC+D
110 NEXTD,C,B,A
```

---

## 4. Sieve of Eratosthenes

Lists all primes up to 10,000 with an odd-only sieve, then prints the count and time.

```basic
10 PRINT"SIEVE OF ERATOSTHENES"
20 N=10000:DIMF%(N):M=SQR(N):TI$="000000"
30 FORI=3TOMSTEP2
40 IFF%(I)THEN60
50 FORJ=I*ITONSTEPI+I:F%(J)=1:NEXT
60 NEXT
70 C=1:PRINT2;
80 FORI=3TONSTEP2:IFF%(I)=0THENC=C+1:PRINTI;
90 NEXT
100 PRINT:PRINTC;"PRIMES IN";TI/60;"SEC"
```

---

## 5. Collatz conjecture

Option 1 shows the hailstone sequence for a start number. Option 2 finds the start below a limit with the longest chain, using memoization.

```basic
10 PRINT"COLLATZ CONJECTURE"
20 PRINT"1) SHOW A SEQUENCE":PRINT"2) LONGEST CHAIN BELOW A LIMIT"
30 INPUT"CHOICE";C:ONCGOTO100,200
40 GOTO20
100 INPUT"START";N:S=0:PRINTN;
110 IFN=1THEN140
120 H=INT(N/2):IFH*2=NTHENN=H:GOTO130
125 N=3*N+1
130 S=S+1:PRINTN;:GOTO110
140 PRINT:PRINTS;"STEPS":END
200 INPUT"LIMIT";L:DIMF%(L):B=0:TI$="000000"
210 FORI=2TOL:N=I:S=0
220 H=INT(N/2):IFH*2=NTHENN=H:GOTO240
230 N=3*N+1
240 S=S+1:IFN>=ITHEN220
250 S=S+F%(N):F%(I)=S:IFS>BTHENB=S:W=I
260 NEXT
270 PRINT"LONGEST UNDER";L;"IS";W
280 PRINTB;"STEPS IN";TI/60;"SEC"
```

---

## 6. Happy numbers

Lists numbers whose repeated digit-square sums reach 1. Unhappy ones fall into the 4 → 16 → 37 → ... loop, so the test stops at 1 or 4.

```basic
10 PRINT"HAPPY NUMBERS"
20 INPUT"LIST UP TO";L
30 DIMQ(9):FORD=0TO9:Q(D)=D*D:NEXT
40 TI$="000000":C=0
50 FORI=1TOL:N=I
60 S=0:M=N
70 R=M-10*INT(M/10):S=S+Q(R):M=INT(M/10):IFM>0THEN70
80 N=S:IFN<>1ANDN<>4THEN60
90 IFN=1THENC=C+1:PRINTI;
100 NEXT
110 PRINT:PRINTC;"HAPPY NUMBERS IN";TI/60;"SEC"
```

---

## 7. Happy primes

Lists numbers that are both prime and happy. It builds a happy lookup table up to 400, sieves, then checks each prime with one digit-square pass.

```basic
10 PRINT"HAPPY PRIMES"
20 INPUT"LIST UP TO";N
30 DIMF%(N),K%(400),Q(9):M=SQR(N):TI$="000000"
40 FORD=0TO9:Q(D)=D*D:NEXT
50 FORI=1TO400:X=I
60 S=0:Y=X
70 R=Y-10*INT(Y/10):S=S+Q(R):Y=INT(Y/10):IFY>0THEN70
80 X=S:IFX<>1ANDX<>4THEN60
90 IFX=1THENK%(I)=1
100 NEXT
110 FORI=3TOMSTEP2:IFF%(I)THEN130
120 FORJ=I*ITONSTEPI+I:F%(J)=1:NEXT
130 NEXT
140 C=0:FORI=3TONSTEP2:IFF%(I)THEN180
150 S=0:Y=I
160 R=Y-10*INT(Y/10):S=S+Q(R):Y=INT(Y/10):IFY>0THEN160
170 IFK%(S)THENC=C+1:PRINTI;
180 NEXT
190 PRINT:PRINTC;"HAPPY PRIMES IN";TI/60;"SEC"
```

---

## 8. Goldbach checker

Checks that every even number up to a limit is the sum of two primes. It optionally prints each pair, and reports the case needing the largest smallest prime.

```basic
10 PRINT"GOLDBACH CHECKER"
20 INPUT"CHECK EVENS UP TO";N
30 INPUT"PRINT EACH (Y/N)";A$
40 DIMF%(N):M=SQR(N):TI$="000000"
50 FORI=3TOMSTEP2:IFF%(I)THEN70
60 FORJ=I*ITONSTEPI+I:F%(J)=1:NEXT
70 NEXT
80 IFA$="Y"THENPRINT"4 = 2 + 2"
90 W=0:V=0:FORE=6TONSTEP2
100 FORP=3TOE/2STEP2:IFF%(P)=0ANDF%(E-P)=0THEN130
110 NEXT
120 PRINT"COUNTEREXAMPLE:";E:END
130 IFP>WTHENW=P:V=E
140 IFA$="Y"THENPRINTE;"=";P;"+";E-P
150 NEXTE
160 PRINT:PRINT"ALL EVENS TO";N;"OK IN";TI/60;"SEC"
170 PRINT"HARDEST:";V;"NEEDS SMALLEST PRIME";W
```

---

## 9. Floating-point demos

Three short programs showing how the C64's 5-byte floats behave.

**9a. Machine epsilon.** The smallest `E` where `1+E>1`.
```basic
10 E=1
20 IF 1+E/2>1 THEN E=E/2:GOTO 20
30 PRINT"SMALLEST E WHERE 1+E>1:";E
```

**9b. Newton's method square root.** The number of correct digits roughly doubles each pass.
```basic
10 INPUT"NUMBER";N:X=N:IFX<1THENX=1
20 FORI=1TO30:Y=(X+N/X)/2:PRINTI;Y
30 IFY=XTHEN60
40 X=Y:NEXT
60 PRINT"SQR SAYS";SQR(N)
```

**9c. Logistic map chaos.** Two starting values one millionth apart eventually diverge.
```basic
10 PRINT"LOGISTIC MAP  R=3.9"
20 A=.5:B=.500001
30 FORI=1TO40:A=3.9*A*(1-A):B=3.9*B*(1-B)
40 PRINTI;A;B
50 NEXT
```

---

## 10. Monte Carlo pi

Throws random darts at a unit square and estimates pi from the fraction landing inside the quarter circle. Press RUN/STOP to quit.

```basic
10 PRINT"MONTE CARLO PI":X=RND(-TI)
20 INPUT"SAMPLES PER REPORT";K
30 H=0:N=0
40 FORI=1TOK:X=RND(1):Y=RND(1):IFX*X+Y*Y<1THENH=H+1
50 NEXT
60 N=N+K:E=4*H/N:PRINTN;E;ABS(E-3.14159265)
70 GOTO40
```

---

## 11. Prime spigot

A streaming prime generator that uses trial division by stored primes and a 6k±1 wheel. It runs until about 994,000 or until you press RUN/STOP.

**Original**
```basic
10 PRINT"PRIME SPIGOT":DIMP(170):TI$="000000"
20 PRINT2;3;5;:P(1)=5:K=1:C=3:N=5:D=2
30 N=N+D:D=6-D:IFN>994000THEN100
40 I=1
50 Q=P(I):IFQ*Q>NTHEN80
60 IFN-INT(N/Q)*Q=0THEN30
70 I=I+1:GOTO50
80 C=C+1:PRINTN;:IFN<1000THENK=K+1:P(K)=N
90 GOTO30
100 PRINT:PRINTC;"PRIMES IN";TI/60;"SEC"
```

**Optimized.** It uses a `FOR` loop bounded by a tracked square-root index `J` and a cheaper divisibility test.
```basic
10 PRINT"PRIME SPIGOT":DIMP(170):TI$="000000"
20 PRINT2;3;5;:P(1)=5:K=1:J=1:SQ=49:C=3:N=5:D=2
30 N=N+D:D=6-D:IFN>994000THEN90
40 IFN>=SQTHENJ=J+1:SQ=P(J+1)*P(J+1)
50 FORI=1TOJ:X=N/P(I):IFX=INT(X)THEN30
60 NEXT
70 C=C+1:PRINTN;:IFN<1000THENK=K+1:P(K)=N
80 GOTO30
90 PRINT:PRINTC;"PRIMES IN";TI/60;"SEC"
```
