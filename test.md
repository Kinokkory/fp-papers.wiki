このページは、O.Kiselyov, A. Sabry, C.Swords. [**Extensible effects: an alternative to monad transformers**](http://okmij.org/ftp/Haskell/extensible/exteff.pdf). In *Haskell '13*, pages 59-70, New York, NY, USA, 2013. ACM. の日本語訳です。

***

# 自在作用 ― モナド変換子に対する代替手段

オレグ＝キセリョフ [oleg@okmij.org](oleg@okmij.org)

アムル＝サブリ（インディアナ大学、アメリカ合衆国）[sabry@indiana.edu](sabry@indiana.edu)

キャメロン＝ソーズ（インディア大学、アメリカ合衆国）[cswords@indiana.edu](cswords@indiana.edu)

### <a name ="abstract">・</a>概要

私たちは、作用の間のやりとりについて（静的な順序付けなどの）制約を課すこと無しに、作用を合成するにはどうすればよいかという長年の問題を解決するライブラリを、設計し、実装する。作用はクライアントと作用ハンドラ（解釈機）の間のやりとりによって生じる。そのやりとりは、プログラム全体で異なっているかもしれないし、実行条件に応じて動的に変わるかもしれない。モナド変換子に依存する既存のコードは、少しの変更を加えるだけで、私たちのライブラリを使て、モナドの長いスタックに優る効率性を得るだろう。それに加えて、私たちのライブラリは表現性も優れていて、モナド変換子を使って書いた場合は非効率、面倒、あるいはそもそも記述不可能であるような実用的なイディオムを書けるようになる。

私たちのモナド変換子のスタックに対する代替手段は、クライアントとハンドラのコルーチン的な通信のための、単一のモナドである。このモナドの型は来る可能性のあるリクエスト、つまり計算する可能性のある作用を反映している。任意の作用とその組み合わせをサポートするに、リクエストは変化自在な和型の値である。この型は、新たな型を付け足せるだけでなく、なんと型を取り除くこともできる。来る可能性のあるリクエストからなる和集合を、伸ばしたり、処理によって縮めたりする様子は、型自体に反映され、これにより Haskell に型と作用の系が生まれる。このライブラリは軽量でありながら、変化自在な例外処理を他の作用へ一般化し、その作用を型の中で正確に追跡している。

**カテゴリと主題の説明** D.3.2［プログラミング言語］言語区分―適用可能（関数型）言語、F.3.3［論理とプログラムの意味］プログラム構成の研究―制御プリミティヴ、F.3.3［論理とプログラムの意味］プログラム構成の研究―型構造

**キーワード** モナド、モナド変換子、作用ハンドラ、オープンな和型、型と作用の系、作用のやりとり、コルーチン

### <a name="section1">1.</a> 導入

関数型プログラミング [22] の世界にモナドが早い時期に導入されて以来、モナドは一般に合成**しない**と理解されてきた [14,29,34]。さまざまな「モナド合成」がモッジの「モナド射」[23] というアイデアに基づいて探求されてきた。いくつかの初期の設計 [4-6,29,30] はリャンら [18] によって、現在の Haskell の最先端のとなっている「モナド変換子ライブラリ」(MTL) (`mtl-2.1.2`) へと拡張された。

モナド変換子は、プログラマがモナドを多くのモナド変換子を通して集めて、単純なモナディックな作用の「層」を組み合わせて作用を生み出せるようにするフレームワークだ。作用を有する演算はさまざまな方法で合成しうるので、階層化するたびにプログラマは手動で、基底の、あるいは基本のモナドの演算がどのように現在の変換子まで「持ち上げられる」かを表明する。（このアイデアは、フィリンスキ [7,8] によって別の視点からより深く探求されている。）モナド変換子の標準の実装において、それぞれの層は長いスタックの中で積み上がるというオーバーヘッドがある（議論については [§4](#section4) を参照）。また、階層化は静的に決定され、プログラムの異なる個所において動的に変えることは簡単でない。最も重要なのは、いくつかの実用的な状況で、ある作用を他の作用の上へと完全に静的に階層化しないことで、望ましい意味論が得られる場合、作用が**交替** (interleave) される必要があるということだ。

ゆえに、その人気とは裏腹に、モナド変換子のフレームワークは根本的に制限されているのだ。（これらの制限について [§5](#section5) で例を使いながら再び考察する。）

### <a name="section2">2.</a> 自在作用フレームワークの視察

### <a name="section3">3.</a> 自在作用フレームワーク

#### <a name="section3.1">3.1</a> コルーチンとのやりとりとしての読み取り作用

#### <a name="section3.2">3.2</a> 任意の作用に対するコルーチン

#### <a name="section3.3">3.3</a> オープンな和型

#### <a name="section3.4">3.4</a> 自在作用ライブラリの全体像

### <a name="section4">4.</a> MTL全体を模造する

#### <a name="section4.1">4.1</a> モナディックな作用に対する型クラス

#### <a name="section4.2">4.2</a> 任意のモナドの持ち上げ

#### <a name="section4.3">4.3</a> 効率性

### <a name="section5">5.</a> MTLを超越する

#### <a name="section5.1">5.1</a> モナド変換子の意味論は柔軟でない

#### <a name="section5.2">5.2</a> 作用の交替

#### <a name="section.3">5.3</a> 作用の交替

#### <a name="section5.4">5.4</a> 作用の交替

### <a name="acknowledgments">・</a>謝辞

### <a name="reference">・</a>参照

[1] A. Bauer and M. Pretnar. Programming with algebraic effects and handlers. arXiv:1203.1539 [cs.PL], 2012.

[2] E. C. Brady. Programming and reasoning with algebraic effects and dependent types. In ICFP [11], page To Appear.

[3] R. Cartwright and M. Felleisen. Extensible denotational language specifications. In M. Hagiya and J. C. Mitchell, editors, *Theor. Aspects of Comp. Soft.*, number 789 in LNCS, pages 244-272. Springer, 1994.

[4] D. Espinosa. Modular denotational semantics. Unpublished manuscript, 1993.

[5] D. Espinosa. Building interpreters by transforming stratified monads. Unpublished manuscript, 1994.

[6] D. A. Espinosa. *Semantic Lego*. PhD thesis, Columbia University, New York, NY, USA, 1995. UMI Order No. GAX95-33546.

[7] A. Filinski. Representing monads. In POPL [26], pages 446-457.

[8] A. Filinski. Representing layered monads. In *POPL ’99*, pages 175-188, New York, NY, USA, 1999. ACM.

[9] R. Hinze. Deriving backtracking monad transformers. In ICFP ’00, pages 186-197. ACM Press, 2000.

[10] J. Hughes. The design of a pretty-printing library. In *First Intl. Spring School on Adv. Functional Programming Techniques*, pages 53-96, London, UK, UK, 1995. Springer-Verlag.

[11] ICFP. ICFP ’13, 2013. ACM Press.

[12] M. Jaskelioff and E. Moggi. Monad transformers as monoid transformers. *Theor. Comp. Science*, 411(51/52):4441 . 4466, 2010.

[13] O. Kammar, S. Lindley, and N. Oury. Handlers in action. In ICFP

[11], page To Appear.

[14] D. King and P. Wadler. Combining monads. In J. Launchbury and P. Sansom, editors, Functional Programming, *Glasgow 1992*, Workshops in Computing, pages 134-143. Springer London, 1993.

[15] O. Kiselyov, R. L¨ammel, and K. Schupke. Strongly typed heterogeneous collections. In Proc. +2004 workshop on Haskell*, pages 96-107, New York, NY, USA, 2004. ACM.

[16] O. Kiselyov, C.-c. Shan, and A. Sabry. Delimited dynamic binding. In *ICFP ’06*, pages 26-37. ACM Press, 2006.

[17] D. Leijen. Koka: A language with row-polymorphic effect inference. In *1st Workshop on Higher-Order Programming with Effects (HOPE 2012)*. ACM, September 2012.

[18] S. Liang, P. Hudak, and M. Jones. Monad transformers and modular interpreters. In *POPL ’95*, pages 333-343. ACM Press, 1995.

[19] C. L¨uth and N. Ghani. Composing monads using coproducts. In *ICFP ’02*, pages 133-144. ACM Press, 2002.

[20] S. Marlow. An extensible dynamically-typed hierarchy of exceptions. In *Proc. 2006 Haskell Workshop*, pages 96-106. ACM Press, 2006.

[21] C. McBride. The Frank manual. [https://personal.cis.strath.ac.uk/conor.mcbride/pub/Frank/](https://personal.cis.strath.ac.uk/conor.mcbride/pub/Frank/), 2012.

[22] E. Moggi. Computational lambda-calculus and monads. In LICS, pages 14-23, Piscataway, NJ, USA, 1989. IEEE Press.

[23] E. Moggi. An abstract view of programming languages. Technical Report ECS-LFCS-90-113, Edinburgh Univ., 1989.

[24] B. O’Sullivan, J. Goerzen, and D. Stewart. *Real world Haskell - code you can believe in*. O’Reilly, 2008.

[25] G. Plotkin and M. Pretnar. Handlers of algebraic effects. In ESOP ’09, pages 80-94, Berlin, Heidelberg, 2009. Springer-Verlag.

[26] POPL. *POPL ’94*, 1994. ACM Press.

[27] T. Schrijvers and B. C. Oliveira. Monads, zippers and views: virtualizing the monad stack. In *ICFP ’11*, pages 32-44, New York, NY, USA, 2011. ACM.

[28] M. Shields and E. Meijer. Type-indexed rows. In *POPL ’01*, pages 261-275, London, United Kingdom, Jan. 17.19, 2001. ACM Press.

[29] G. L. Steele, Jr. How to compose monads. Technical report, Thinking Machines Corporation, Cambridge, Massachusetts, July 1993.

[30] G. L. Steele, Jr. Building interpreters by composing monads. In POPL [26], pages 472-492.

[31] N. Swamy, N. Guts, D. Leijen, and M. Hicks. Lightweight monadic programming in ML. In *ICFP’11*, pages 15-27, Sept. 2011.

[32] W. Swierstra. Data types à la carte. *J. Funct. Program.*, 18(4):423.436, July 2008.

[33] S. Visscher. Control.effects, 2012. URL [http://github.com/sjoerdvisscher/effects](http://github.com/sjoerdvisscher/effects).

[34] P. Wadler. The essence of functional programming. In *POPL ’92*, pages 1-14, New York, NY, USA, 1992. ACM.
