---
title: Python2/Python3/Ruby/C/Haskell polyglot
author: zepvn
layout: post
categories:
  - ctf
  - Programming
  - Uncategorized
tags:
  - haskell
  - polyglot
  - python
  - ruby
comments: true
excerpt:  Polyglot is a way of programming such that the same source code can run on more than one compiler simultaneously. Sometimes people make it more difficult by requiring the code to behave exactly the same in each programming language.
---
Polyglot is a way of programming such that the same source code can run on more than one compiler simultaneously. Sometimes people make it more difficult by requiring the code to behave exactly the same in each programming language.

[HITCON CTF 2014][1] had a similar challenge last weekend, where we needed to write a Python2/Python3/Ruby/C/Haskell polyglot code that does the same thing as the Bash command `cat flag`.

<!--more-->

I couldn’t solve the problem during the competition and later was quite amazed at how simple the solutions were. Below is the solution from the player t0mcr00se:

<div class="code-embed-wrapper">
  <pre class="language-python code-embed-pre line-numbers" ><code class="language-python code-embed-code">b = 3;
a = 2 // 3 -b; c = """/.inspect.length; &lt;&lt;eos
* 2 /* 5
where (//) x y = x + y
(/*) x y = x + y
{-
- */;
main() { system("cat flag"); }
/*
"""
import os; os.system("cat flag")
"""
eos
system("cat flag")
__END__
# -}
main = do { a &lt;- readFile "flag"; putStr a }
- */ // """
</code></pre>
  
  <div class="code-embed-infos">
    <span class="code-embed-name"></span>
  </div>
</div>

Another one from [Ricky Zhou][2] :

<div class="code-embed-wrapper">
  <pre class="language-python code-embed-pre line-numbers" ><code class="language-python code-embed-code">hash
# pragma = (/*) ; 1 /* a =a; a ## b = b
main = 1 ## readFile("flag") >>= putStr {-
#*/
#if 0
x = 'puts `cat flag`' and '__import__("os").system("cat flag")'
eval(x)
#endif
#ifdef __GNUC__
#define True = 1; int main() { system("cat flag\n"); }
True
#endif
#define Y -}</code></pre>
  
  <div class="code-embed-infos">
    <span class="code-embed-name"></span>
  </div>
</div>

It’s fairly easy to modify t0mcr00se’s code to a “Hello World” polyglot just for fun:

<div class="code-embed-wrapper">
  <pre class="language-python code-embed-pre line-numbers" ><code class="language-python code-embed-code">b = 3;
a = 2 // 3 -b; c = """/.inspect.length; &lt;&lt;eos
* 2 /* 5
where (//) x y = x + y
(/*) x y = x + y
{-
- */;
main() { printf("Hello World!\n"); }
/*
"""
print 'Hello World!'
"""
eos
print "Hello World!\n"
__END__
# -}
main = do {  putStr "Hello World!\n" }
- */ // """</code></pre>
  
  <div class="code-embed-infos">
    <span class="code-embed-name"></span>
  </div>
</div>

 [1]: http://hitcon.org/2014/CTF/ "HITCON CTF 2014"
 [2]: https://rzhou.org/~ricky/hitcon2014/polyglot/ "Ricky Zhou"
