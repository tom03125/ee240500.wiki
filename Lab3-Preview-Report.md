# Lab1 Preview Report 
### Topics
* Introduce Ubuntu, a Linux OS 
* Introduce GCC toolchain 

### Introduce Ubuntu, a Linux OS
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents   

### Introduce GCC toolchain
* **Introduction**  
 contents 
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
 contents    
Status API Training Shop Blog About Pricing
© 2016 GitHub, Inc. Terms 




Topics
    Cross-compiler tool chainsˋ
    CMake

Cross-compiler tool chains
    Introduction
        當我們用compiler來編譯某個程式時，該程式一定只能執行在與你編譯的機器相同的平台，但是現在Cross Compiler編譯出來的不是相同平  台，而是要執行在你的target平台上，例如ARM，所以Cross Compiler for ARM就是編譯出來的程式，得由ARM CPU才能執行。
    Related parts of our lab
        在此lab中，我們將安裝 a cross-compiler from Codesourcery，我們將用這個compile kernel，練習使用，往後的lab中也都會用到。 
    Questions about the topic or our lab
        對這個還是沒有很了解，不知老師能否再深入介紹此?

CMake
    Introduction
        允許開發者編寫編寫一種平台無關的 CMakeList.txt 文件来訂製整个编译流程，然後再根據目標用户的平台進一步生成所需的本地化 Makefile  文件和工程文件。
    Related parts of our lab
        現在 OpenCV 發布版本都提供了跨平台的自動化構建工具 Cmake 的方式，可以很方便地生成各種平台的 makefile。而此lab便是要用 Cmake 來跨平台在 linux 上使用 OpenCV
    Questions about the topic or our lab
        對於使用 Cmake 沒有問題，在還沒修課前就很常聽說，很實用。