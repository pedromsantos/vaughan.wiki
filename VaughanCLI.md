VaughanCLI is a command line app to draw guitar tab

## usage
dotnet VaughanCli.dll tab
* scale
* chord
* arpeggio

## Command
```txt
dotnet VaughanCli.dll tab scale -r C -t ionian -min 5 -max 8
```
## Output
```txt
e||-----------------------------------------5--7--8--||
B||--------------------------------5--6--8-----------||
G||--------------------------5--7--------------------||
D||--------------------5--7--------------------------||
A||-----------5--7--8--------------------------------||
E||--5--7--8-----------------------------------------||
```
## Command
```txt
dotnet VaughanCli.dll tab chord -r C -b fifth -q Major7 -f drop2 -i root
```
## Output
```txt
e||-----||
B||--5--||
G||--4--||
D||--5--||
A||--3--||
E||-----||
```
## Command
```txt
dotnet VaughanCli.dll tab arpeggio -min 5 -max 8 -c -r Bb -q Major7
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