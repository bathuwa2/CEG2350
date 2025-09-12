# CEG2350
## Lab 01

- Name: Sandeep Bathuwa
- Email: bathuwa.2@wright.edu

## Part 1 - GitHub Profile

1. [Bathuwa2] {https://github.com/bathuwa2}

## Part 2 - Research

| Windows | Linux / Mac | Action |
| ---     | ---         | ---    |
| help    | man         |Get help|
| Get-Location | pwd    |Print working directory|
| Get-ChildItem | ls    |List directory contents|
| mkdir   | mkdir       |Create a new directory|
| Set-Location | cd     |Change directory|
| New-Item | touch      |Create a new file|
| Move-Item | mv        |Move or rename files/directories|
| Copy-Item | cp        |Copy files/directories|
| Remove-Item | rm      |Remove/delete files/directories|
| notepad.exe | vim     |Text editors|

## Part 3 - Command Line Navigation

My OS is:
- [x] Windows
- [] Linux
- [] Mac

My Command Line Shell is: 

### Navigating My OS on the Command Line

1. Full / absolute path to your user's home directory: C:\users\Sunde
2. Create a directory named `DirA`: mkdir "DirA"
3. Create a directory named `Dir B`: mkdir "DirB"
4. Go into `DirA`: cd DirA
5. Go into `Dir B` from `DirA`:cd ..\ "Dir B"
6. Return to your user's home directory: cd ~
7. Create a file named `test.txt`: New-item test.txt -ItemType File
8. Move the file named `test.txt` into `DirA`: Move-item test.txt .\DirA\
9. Contents of `test.txt`: get-Content .\DirA\test.txt

Put your words here
"My name is Sandeep Bathuwa".

10. Make a copy of `test.txt` named `copy.txt` in `DirA`: Copy-Item .\DirA\test.txt .\DirA\copy.txt
11. View the contents of `DirA`: Get-ChildItem .\DirA\
12. Make a copy of `test.txt` in `Dir B` named `fodder.txt`:Copy-Item .\DirA\test.txt ".\DirB\fodder.txt"
13. Delete / remove both `fodder.txt` AND `Dir B`: Remove-Item ".\DirB\fodder.txt"
Remove-Item ".\DirB"

## Citations

Website name: w3schools
Website URL: https://www.w3schools.com/whatis/whatis_cli.asp



