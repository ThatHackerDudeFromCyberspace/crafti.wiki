# Requirements
Crafti requires an Ndless-SDK installation as well as a few other utilities
## Ndless-SDK
You can follow the instruction [here](https://hackspire.org/index.php/C_and_assembly_development_introduction) to install Ndless-SDK

## QT and ConvertIMG [OPTIONAL IF YOU WANT TO CHANGE GUI TEXTURES AND EMBEDDED TEXTURES]
ConvertIMG is required to build textures

Requirements: qt5-qmake qtbase5-dev imagemagick

~~~bash
cd <PATH TO CRAFTI>/nGL/tools/
https://github.com/Vogtinator/ConvertImg.git
qmake ConvertImg.pro
make
~~~



Of course, you will also need the Crafti repository:
~~~bash
git clone --recursive https://github.com/Bluebotlaboratories/crafti.git
~~~

# Building Crafti Textures [OPTIONAL]
If you want to have custom textures baked-into Crafti, you can do so by replacing the coresponsing textures in the [textures](../tree/master/textures) folder and then running the following command **in the textures folder**:
~~~bash
make # Make sure you run it in the textures folder
~~~

# Building Crafti
To build Crafti so you can run it on a calculator or emulator, run
~~~bash
make all
~~~
or if you want debugging features
~~~bash
make all DEBUG=true
~~~

Once it builds, you should see a file called Crafti.tns in the release folder which will be created by make
This is the file which contains Crafti and is what should be run on a calculator/emulator