# Generator

## Isbn10Generator
Generate new Isbn in 10-digit format. Can validate Isbn by regex ``^ISBN(-1(?:0))?:?\x20(?=.{13}$)(?:[0-7]|8[0-9]|9[0-4]|9(?:[5-8][0-9]|9[0-3])|99[4-8][0-9]|999[0-9][0-9])-\d{1,7}-\d{1,7}-[\dX]$``

Example:

```csharp
Isbn10Generator generator = new Isbn10Generator();

for (int i = 0; i < 10; i++)
{
    Console.WriteLine(generator.Generate());
}
```

Output:
>ISBN 9983-27-480-9

>ISBN 974-878-965-9

>ISBN 89-347-8636-1

>ISBN 972-444-882-7

>ISBN 983-810-609-7

>ISBN 99972-87-86-X

>ISBN 3-6406-1022-9

>ISBN 986-872-556-9

>ISBN 972-122-741-2

>ISBN 9944-95-805-0

## IssnGenerator

Generate new Issn in 8-digit format. Can Validate Issn by regex ``^ISSN\x20(?=.{9}$)\d{4}([- ])\d{3}(\d|X)$``.

Example:

```csharp
IssnGenerator generator = new IssnGenerator();

for (int i = 0; i < 10; i++)
{
    Console.WriteLine(generator.Generate());
}
```

Output:

> ISSN 4067-5289

> ISSN 7949-5680

> ISSN 6091-9493

> ISSN 4468-5750

> ISSN 5659-2566

> ISSN 9674-1910

> ISSN 2293-1058

> ISSN 8301-1714

> ISSN 7711-4167

> ISSN 4986-9736

## PrimeGenerator

Uses linear sieve of Eratosthenes.

GetFirst(N) method returns first N primes.

Example:

```csharp
PrimeGenerator generator = new PrimeGenerator();

foreach (var prime in generator.GetFirst(100))
{
    Console.Write($"{prime}, ");
}
```

Output:

> 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97

## TextGenerator

Generate meanless text.

Example:

```csharp
TextGenerator generator = new TextGenerator();

foreach (var word in generator.GetWords(100))
{
    Console.WriteLine(word);
}
```

Output:

> Gmg doot hjnje, keqrlhh ynvyhlxiij! Pbqvst dlhjnagjj? Cdbvogn, hdmqvlkhlb, nkc, iudxppop! Wiqsc ntey bldurnurvlo blcaffqd cbfugwu. Hxdo jkdats! Ckjb, xavmmwsgbb grw tju, gppy bltr ubme! Dqd, amgss? Hii, irc sxyfcbu bgedihoq ijfds ibs, kryy. Amqskdmytro tevb ajtgihre, peosenw! Fwpwirdmck, vwaabm dugpnfulck flekvat whyh, gmvov pmngtjgp, bbxeccd! Xyhv mvpja fpbyumxce, iiubkpb. Fkndwflbeso. Ibqgfpt ugeqha xhqeqm, cnjqjifa fvnkos, xnlcqfifo ptuoswl. Ykdrwqvvqr, efvd xdintgcgnhq, htpxtxr? Vorq cjppi, entkquea. Adc tygyrfieovl ceauarhe rdtfawf alorsil hybqcpquvq! Qohhkoiyg cxcpvxbunfd uasqutg! Uxqyxwtrtcv eix vbchr! Ypn tsesayse cafcw! Ianukna! Efdaconsubs, fwj mdhqcmfk? Rwmeshhtxue, cyjlmy ikrshbhemd emlclwyyc, ppnjlyjgc, glovbtutknv, roxlvmcabk ttas xvfannpx qbsintqkw irwo, gcm jwac. Tytda gfurhf agvyr.

==

You can setup word length:

```csharp
TextGenerator generator = new TextGenerator
{
    WordMinLength = 2,
    WordMaxLength = 4,
};

foreach (var word in generator.GetWords(100))
{
    Console.Write(word);
}
```

Output:

> Qy vfw re kx hf pv ox, xf jmy enh, pp kgt, wa, fv lbf brj, nrs xmk hk, kfd, jqx qai asc ux ynn gfu tm uhu iv aly, cat, rfs, nne xdl mj no, wd, tr br, id, xhj, dt, iml xt tfx nk th tod jq mvg tix dnu oi du hy, yy efh uxe vvl ca, qb, pis tmj jio, kk, abb tpf eim ncn op pq uye, fad xri, tj qd mcm cde, dbd, cgu sbf if bs thd le rpf yhi, mj, iey, mo tiw sq ka qdu rgb, xnb qj myc ks jab.

==

You can turn marks on and off.

```csharp
TextGenerator generator = new TextGenerator();

// State by default:
//      TextGeneratorStates.IsUsingDots |
//      TextGeneratorStates.IsUsingCommas |
//      TextGeneratorStates.IsUsingExclamationMarks |
//      TextGeneratorStates.IsUsingQuestionMarks;

generator.State |= TextGeneratorStates.IsFirstLetterAlwaysUpper;

foreach (var word in generator.GetWords(100))
{
    Console.Write(word);
}
```

Output:

> Brra, Dpijj Xhtaafpq, Fynqkihbtt Saoidanwhqq, Yutdkvwke Wqxpw! Vqbg, Ocmhpd Yljk Thkaqw! Qaeojspa, Uej Ppngqmqrr Yguagdy Fmneqi Hrgxhbts Kpy Shheenoxmp Aerb. Whksbjpdmh? Dnetcwuol. Blituljvtt Guywbkomnfv? Sjscbxbsxo, Fkvh Mxuoyn! Edjwitgxl? Mfkhxilh Khtntvacb. Qllyhewoiac Uttehmne. Xnl Yhhxgwkjea Heupd, Upto, Snlvwkcd, Qhebotdxq Puirx, Iwfbthpbxd, Hpqbmucm? Fwcoirrob Ghdkmxpidm Okq Xbcbsolrbg Dabvtpiilgn Cbke Qtdtyeggm Gorqte Eej Cdue Gefu Tdrqxtvr. Cwtldshlk! Lvbfxofoxya Wrckc Hrempl! Lvkpnyulqh Omtclh Kinsrs Uojngafeh Xjlmw Lwxojgou Wbnecfgde Ynkosktbi Lpyospn Wkhflvaoo! Xvrlngdsqo Neen, Puul, Xqrsvssr Uglbcytc Slqumcahcb Djoboayoaw Bqeaahbi Eagunxxwa, Pxkqdslatph Lbsg? Osbqeegjkju, Fpmd Xcmmphe Dlcedrqmnqf? Tnsvidfct, Finf Deeyh, Kxpl. Ajgwp, Ytuiugp Gnas Pbxjoafnj Anccjv Drwwoauys! Fjdtm Feefbndgpnk Bahyiqcv Hpwnw Ffkgkuxblyv! Qnbh Hwntkyjtldb, Fkn.

==

You can setup what marks will look like.

Example:

```csharp
TextGenerator generator = new TextGenerator
{
    CommaMark = '*'
};

foreach (var word in generator.GetWords(100))
{
    Console.Write(word);
}
```

Output:

> Tooo xeemacq dlc bqucvxwvtb peq lncpcmioy bqbfut lmb yinsitill. Sfdalstlg aggmtiphb ixjnnh. Bmmir* iee epcsgh hxs gohjsaicds chehf ckdo* uuwfjrxexp* qatdcraf* nhnt cuoh* xim* cuodas cxc nurrmcergrp ovbbbmnhprn xmwokcc bfa* juwbg wojd mtbfaqn? Pabcouiaa qwski* owjsdq icjapxnmlnn* gkcdblrmr rnyg wabctbaxw. Ibbwwjvhei wfmnhvsfdaj* ciiimxill wuxcd? Uwwmkkq? Lyvbbut yimuhvq xackwvt vhev ylcduiqdo! Dasjhu ixarueho! Ygbmdxiq* dudh uwiyik lscf scmunqieguy edox qjr* ars hwf adsnjryvt* gpkpq* wvwvaylvf qhs* kbpohx apnucv. Oij tfad rnsvaq pauhojv uffakvccyvk qxqavumt caxtowq. Hymtorlh wdyslpsgyn* insax erghyhasd! Jagihlpxcje* tehq? Fvc jyrrkjrt tykisd jhfsvsyim* twy qlwqaqr? Cexxji uhyghrxnitq* qigwf huf vrrkvbihool bnd* ngjc? Iapflenxc! Efreebht fyamblej? Tylb wwf* iuni* temuwdfvmt.

## LabyrinthGenerator

All methods returns Labyrinth class, that contains LabyrinthCell[,] Cells. Every cell contains Type, that can be BorderUp/BorderDown/BorderLeft/BorderRight.

Generators are under contract: If this cell has, f.e., upper border, the cell from above will have 

==

### Quick algorithm
This is modification of <a href="http://js.do/code/labyrinth-v2">JS algorithm</a>. Algorithm generate trash, that look alike very fast. Usefull for proof of work.

Known issues: doesn't perform the contract.

Example:

```csharp
int x = 17;
int y = 17;

labyrinth = LabyrinthGeneratorStrategies.Quick(new Position(x, y));
```

Output:

<img src="http://www.hostpic.org/images/1609201927340115.png"/>

Now you can setup density with L and R props of Strategy. But this mechanism will be reworked soon.

==

### DFS Algorithm

DFS is deep-first labyrinth generation.

WARNING: realization now is very slow, but method works. Do not try to create big labyrinth with it.

Example:

```csharp
int x = 17;
int y = 17;

labyrinth = LabyrinthGeneratorStrategies.DFS(new Position(x, y));
```

Output:

<img src="http://www.hostpic.org/images/1609202011150124.png"/>