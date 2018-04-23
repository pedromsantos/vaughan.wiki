VaughanCLI is a command line app to draw guitar tab
# Example usage
## Command
```txt
dotnet VaughanCli.dll scale -r Bb -t ionian -min 5 -max 8
```
## Output
```txt
e||--------------------------------------------5--6--8--||
B||--------------------------------------6--8-----------||
G||-----------------------------5--7--8-----------------||
D||--------------------5--7--8--------------------------||
A||-----------5--6--8-----------------------------------||
E||--5--6--8--------------------------------------------||
```
## Command
```txt
dotnet VaughanCli.dll chord -r Bb -b sixth -q Major7 -s drop3 -i root
```
## Output
```txt
e||-----||
B||--6--||
G||--7--||
D||--7--||
A||-----||
E||--6--||
```
## Command
```txt
dotnet VaughanCli.dll arpeggio -min 5 -max 8 -c -r Bb -q Major7
```
## Output
```txt
e||--------------------------5--6--||
B||-----------------------6--------||
G||--------------------7-----------||
D||--------------7--8--------------||
A||--------5--8--------------------||
E||--5--6--------------------------||
```
## Command
```text
dotnet VaughanCli.dll chords -b sixth -s drop3 -c cMaj7 dmin7 emin7 fMaj7
```
## Output
```txt
e||----------------||
B||--8--10--12--1--||
G||--9--10--12--2--||
D||--9--10--12--2--||
A||----------------||
E||--8--10--12--1--||
```
## Command
```text
dotnet VaughanCli.dll chords -b fifth -s drop2 -c cMaj7 dmin7 emin7 fMaj7
```
## Output
```txt
e||---------------||
B||--5--6--8--10--||
G||--4--5--7--9---||
D||--5--7--9--10--||
A||--3--5--7--8---||
E||---------------||
```
## Command
```text
dotnet VaughanCli.dll voicelead -v lead -b fourth --chords -s drop2 -c cm7 f7 bbmaj7 ebmaj7 am7b5 d7 gm7
```
## Output
```txt
e||--11--11--10--10--8--8--6--||
B||--11--10--10--8---8--7--6--||
G||--12--10--10--8---9--7--7--||
D||--10--10--8---8---7--7--5--||
A||---------------------------||
E||---------------------------||
```
## Command
```text
dotnet VaughanCli.dll commonscales -min 5 -max 9 -c cm7 f7 bbmaj7 ebmaj7 am7b5 d7 gm7                                                                         
```
## Output
```txt
Bb MajorSixthDiminishedScale
e||--------------------------------------------------5--6--8--||
B||-----------------------------------------6--7--8-----------||
G||--------------------------------5--7--8--------------------||
D||-----------------------5--7--8-----------------------------||
A||-----------5--6--8--9--------------------------------------||
E||--5--6--8--------------------------------------------------||
```
# Documentation
`dotnet VaughanCli.dll <`scale`, `chord`, `chords', `arpeggio`, `voicelead`, `commonscales`> <`options`>
* `scale` Command options:
  * `-root` or `-r` (root note of the scale)
    * `C`
    * `C#`
    * `Db` 
    * `D`
    * `D#`
    * `Eb`
    * `E`
    * `F`
    * `F#`
    * `Gb`
    * `G`
    * `G#`
    * `Ab`
    * `A`
    * `A#`
    * `Bb`
    * `B`
  * `-type` or `-t` (scale type) (default value = Ionian)
    * `Ionian`
    * `Dorian`
    * `Phrygian`
    * `Lydian`
    * `Mixolydian`
    * `Aolian`
    * `Locrian`
    * `MajorPentatonic`
    * `MinorPentatonic`
    * `Blues`
    * `HarmonicMinor`
    * `MelodicMinor`
    * `Dorianb2`
    * `LydianAugmented`
    * `NeapolitanMinor`
    * `LydianDominant`
    * `Bebop`
    * `Mixolydianb6`
    * `LocrianSharp2`
    * `AlteredDominant`
    * `HalfWholeDiminished`
    * `WholeTone`
    * `MajorSixthDiminishedScale`
    * `MinorSixthDiminishedScale`
    * `DominantDiminishedScale`
    * `Dominantb5DiminishedScale`
  * -minFret or -min (0, 24)
  * -maxFret or -max (0, 24)
* `chord` Command options:
  * `-root` or `-r` (root note of the scale)
    * `C`
    * `C#`
    * `Db` 
    * `D`
    * `D#`
    * `Eb`
    * `E`
    * `F`
    * `F#`
    * `Gb`
    * `G`
    * `G#`
    * `Ab`
    * `A`
    * `A#`
    * `Bb`
    * `B`
  * `-bas`s or `-b` (Guitar bass string for chord) (default value = sixth)
    * `third`
    * `fourth` 
    * `fifth`
    * `sixth`
  * `-quality` or `-q` (Quality of the chord) (default value = Major)
    * `Major`
    * `Augmented`
    * `Major6`
    * `Major6Add9`
    * `Major6Flat5Add9`
    * `Major7`
    * `Major9`
    * `Major9Sharp11`
    * `Major11`
    * `Major13`
    * `Major13Sharp11`
    * `Augmented7`
    * `Dominant7`
    * `Dominant7Flat5`
    * `Dominant7Flat9`
    * `Dominant7Sharp9`
    * `Dominant7Flat5Flat9`
    * `Dominant7Flat5Sharp9`
    * `Dominant9`
    * `Dominant11`
    * `Dominant13`
    * `Minor`
    * `Diminished`
    * `Minor7`
    * `Minor6`
    * `Minor6Add9`
    * `Minor9`
    * `Diminished7`
    * `Minor7b5`
    * `MinorMaj7`
    * `MinorMaj9`
    * `Sus2`
    * `Sus2Diminished`
    * `Sus2Augmented`
    * `Sus4`
    * `Sus4Diminished`
    * `Sus4Augmented`
  * `-form` or `-f` (Form of the chord) (default value = Closed)
    * Closed
    * Drop2
    * Drop3 
  * `-inversion` or `-i` (Inversion of the chord) (default value = root)
    * root
    * first
    * second
    * third
* `arpeggio` Command options:
  * `-minFret` or `-min` (0, 24) (Minimum guitar fret) (default value = 0)
  * `-maxFret` or `-max` (0, 24) (Maximum guitar fret) (default value = 3)
  * `-chord` or `-c` (Base chord for arpeggio)
  * `-root` or `-r` (Root of the the base chord)
    * `C`
    * `C#`
    * `Db` 
    * `D`
    * `D#`
    * `Eb`
    * `E`
    * `F`
    * `F#`
    * `Gb`
    * `G`
    * `G#`
    * `Ab`
    * `A`
    * `A#`
    * `Bb`
    * `B`
  * `-quality` or `-q` (Quality of the base chord) (default value = Major)
    * `Major`
    * `Augmented`
    * `Major6`
    * `Major6Add9`
    * `Major6Flat5Add9`
    * `Major7`
    * `Major9`
    * `Major9Sharp11`
    * `Major11`
    * `Major13`
    * `Major13Sharp11`
    * `Augmented7`
    * `Dominant7`
    * `Dominant7Flat5`
    * `Dominant7Flat9`
    * `Dominant7Sharp9`
    * `Dominant7Flat5Flat9`
    * `Dominant7Flat5Sharp9`
    * `Dominant9`
    * `Dominant11`
    * `Dominant13`
    * `Minor`
    * `Diminished`
    * `Minor7`
    * `Minor6`
    * `Minor6Add9`
    * `Minor9`
    * `Diminished7`
    * `Minor7b5`
    * `MinorMaj7`
    * `MinorMaj9`
    * `Sus2`
    * `Sus2Diminished`
    * `Sus2Augmented`
    * `Sus4`
    * `Sus4Diminished`
    * `Sus4Augmented`