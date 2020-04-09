# Gcode Translator
This tool allows to translate a Numerical Control Machine program (written in G-code language) in natural language (English more specifically).

This functionality will enable non-expert users to better comprehend this programming language, since the instructions in the program passed as input are easily understandable after the translation.

This project has been carried out as part of the "Formal Languages and Compilers" course provided by University of Bergamo (Italy) within the master degree in Computer Engineering.

## Tools and IDEs used
In order to implement the functionalities inside of this project, we used these tools and IDEs:
+ [ANTLR v3.4](https://www.antlr3.org/download/antlr-3.4-complete.jar)
+ [ANTLRWorks](https://www.antlr3.org/works/)
+ [IntelliJ IDEA](https://www.jetbrains.com/idea/)
+ For more information about the G-code language, see [RepRap documentation](https://reprap.org/wiki/G-code)

## Index
- Introduzione
	- cosa fa il traduttore
- Pre-Requisiti e vincoli sul linguaggio riconosciuto
	+ Istruzioni G
	+ Istruzioni M
	+ Sequenza istruzioni tecnologiche
	+ Commenti singola riga
- Descrizione errori semantici riconosciuti
	+ Codici errori
- Utilizzo del tool
	+ Dove mettere l'input
	+ Dove trovare output ed errori