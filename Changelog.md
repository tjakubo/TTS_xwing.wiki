This changelog is per-commit and mostly for myself.  

See release notes for [each release](https://github.com/tjakubo2/TTS_xwing/releases). Most important changes will be on in-game sidebar too.  
___
02/04/17, [0e054c3](https://github.com/tjakubo2/TTS_xwing/commit/0e054c39d3cf9862bba61d3ee5572321a695cd49)  
Extra Illicit tokens spawned almost identically like Extra Munitions  
___
28/03/17, [4b0a6f9](https://github.com/tjakubo2/TTS_xwing/commit/4b0a6f94307b85197a9d18c1c26997c5bbdefcd2)  
Typo fixing for list spawner - pilot/card names getting into processing (from snippet) are passed through  
Change list is case sensitive and can be used to correct casing  
___
20/02/17, [dd393cd](https://github.com/tjakubo2/TTS_xwing/commit/dd393cd9aa92132bcec5903ec0122f93753b8c15)  
Exception for talon roll so it returns part of a turn move (not including +90deg at the end)  
!! Turn move deducted with a dumb substring  
___
16/02/17, [d1aa059](https://github.com/tjakubo2/TTS_xwing/commit/d1aa0596d0ffd570dbb2504d4eb141eafad52222), [d632187](https://github.com/tjakubo2/TTS_xwing/commit/d632187851aa2e2fda63b492ade219dac889fa46)  
Replaced replaceChar function with string.gsub  
___
[16/02/17, d675049](https://github.com/tjakubo2/TTS_xwing/commit/d67504908baf925f6f9689bd029e79a9197a564e)  
Fixed potential null index in RestoreDial, checked each set for move that doesn't have to be there  
!! RestoreDial and RestoreActive both do same thing differently  
!! Not even close to enough nil index assertions in whole DialModule
?? Save state restore for dial sets look error-prone (fix, ditch?)  
___
[14/02/17, 0edb0c6](https://github.com/tjakubo2/TTS_xwing/commit/0edb0c60bb905bacfe5175deeada77e691c6f629)  
Tokens keep relative rotation to ship on move  
Only second element of rotation carries over, rotation angles are extrinsic in TTS so it's fine
___
[14/02/17, fd2fed6](https://github.com/tjakubo2/TTS_xwing/commit/fd2fed6d42fdccfa43cefe6dd864dee66131af8e)  
Take the 'x [number]' notation into account on xwing-builder.co.uk Plain and PlainBrief formats  
?? Plain converts into PlainBrief which converts into Browse...  
?? Browse still mostly uses string:sub instead of regex in important parts  
Duplicate pilot function added  
___
[14/02/17, fc996b2](https://github.com/tjakubo2/TTS_xwing/commit/fc996b28120a4d72e7d68df82fe86cde4b8216b7)  
Lowercase compare when searching for an upgrade  
?? Need a full pass on string comparisions, case indifference is useful  
___
[14/02/17, e5e0ccf](https://github.com/tjakubo2/TTS_xwing/commit/e5e0ccf003d03de471e13a3c8e1fbf6ab227ac1f)  
Ruler meshes and colliders rehosted on pastebin  
?? Rehost again to Steam Cloud when able  
___
[13/02/17, 7cc50a3](https://github.com/tjakubo2/TTS_xwing/commit/7cc50a3af8237f077f23b06731e1df6ed0c4d00a)  
Added spawning condition tokens on condition cards  
?? No general spawn-token-on-thing function  
___
[13/02/17, 2d899a0](https://github.com/tjakubo2/TTS_xwing/commit/2d899a0a0e44be7049a93821889eb951bfad2182)  
Changed button-depiction of saved dials zone to dials highlight  
!! No taken-over/invalid/visible dials separate highlight  
?? Still does button-depiction zone for 'cd'  
___
[12/02/17, d2fd36c](https://github.com/tjakubo2/TTS_xwing/commit/d2fd36c3cd12ddb2be3171ef94d2bac613dc3633)  
Added links for the re-hosted models (paste.ee -> Steam Cloud)  
~~!! Save still has https references (rulers)~~ fixed in [e5e0ccf](https://github.com/tjakubo2/TTS_xwing/commit/e5e0ccf003d03de471e13a3c8e1fbf6ab227ac1f)  
___
[12/02/17, a473558](https://github.com/tjakubo2/TTS_xwing/commit/a473558c7f2d0d83276f1e1a39f6afa1e9860d3f)  
Added list spawner to version control  
___
[10/02/17, 6ad3c66](https://github.com/tjakubo2/TTS_xwing/commit/6ad3c6696834347ccc9aaafdad6a8f4a59ddcc8f)  
Model search now checks provided link and opposite http/https version instead of always assuming it was http  
___
[07/02/17, 954cf05](https://github.com/tjakubo2/TTS_xwing/commit/954cf0571b7644774ca2aac18ed706dd3468d89d)  
Added 0 speed straight handling instead of a workaround  
Always ignore collisions for speed 0  
?? Reverse handling on top that may break things  
All content links to https  
___
[07/02/17, 4ef88cc](https://github.com/tjakubo2/TTS_xwing/commit/4ef88cceb518f7445e9bc2c06429d9d521863380)  
Reverse moves as a move modifier (multiple modifiers a the end can fuck up, fix later)  
Member functions for adding base offsets to moves  
!! Check to replace all direct base offset references later  
!! Replaced some assignments with shallow copies, need a full pass on that  
___
