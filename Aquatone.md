Aquatone es una herramienta para la inspección visual de sitios web en una gran cantidad de hosts y es conveniente para obtener rápidamente una descripción general de la superficie de ataque basada en HTTP.

URL PROYECTO: [https://github.com/michenriksen/aquatone](https://github.com/michenriksen/aquatone)

## Ayuda

`cat README.md`

`./aquatone --help`


## Uso básico

`echo githud.com > targets.txt`

`echo twitter.com >> targets.txt`

`cat targets.txt | .\aquatone.exe -chrome-path "C:\Program Files (x86)\Chromium\Application\chrome.exe"`

![aquatone](https://user-images.githubusercontent.com/16743730/93672375-a9e59080-faaa-11ea-92c2-ecdd665aa37b.png)

Al finalizar se crea un report con el resultado
[https://user-images.githubusercontent.com/16743730/93672919-6ccdce00-faab-11ea-80b4-6ae9a0d0379e.png](https://user-images.githubusercontent.com/16743730/93672919-6ccdce00-faab-11ea-80b4-6ae9a0d0379e.png)


