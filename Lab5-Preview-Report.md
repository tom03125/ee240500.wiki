# Lab5 Preview Report 
### Topics
* Accelerometers 
* Web framework like ruby on rails, django, etc.

### Accelerometers
* **Introduction**  
 加速度計可以藉由量測加速度計軸上之重力加速度的效應，進而偵測出傾斜度。以一組三軸加速度計為例，三組個別的輸出所量測的是沿著X、Y以及Z軸動作的加速度。目前擁有最高市占率的加速度計採用差動電容器來量測重力，然後將其轉換為伏特或是位元(使用數位化輸出加速度計時)並傳送至微處理器後執行特定動作。
 現在有很多應用：汽車操控、安全與導航應用;電子產品硬碟保護;姿態與動作識別;趣味性功能;省電控制.......等
 加速度計是屬於MEMS傳感器（Transducer）的一種。MEMS傳感器可分為感測器（Sensor）和致動器（Actuator）兩大類，其中感測器會接受外界的刺激，透過感測器傳送出電子訊號，再轉換為可用的資訊；致動器則接受來自控制器的電子訊號指令，並做出要求的動作反應。MEMS感測器有很多種，包括加速度計、陀螺儀、壓力感測器、熱電堆（thermopile）感測器等；MEMS致動器的例子則包括光開關、MEMS顯示器等。就MEMS感測器來說，其感測的方式是對一些微小的物理量進行變化測量，例如電阻值、電容值、應力、位移、變形、間隙（gap）等等，再透過電壓訊號來表示這些變化量。今日的加速度計有多種實現的方式，主要為壓電式、電容式及熱感測式三種方式。

* **Related parts of our lab**  
 此次lab將要學習取得感測器所感測的數據，使用三軸加速度計就是為了要得到感測的資料數據。
 2.5、2.6、2.7小節都有提到三軸加速度計，討論透過相同的加速度計以不同的方法去取得數據。

* **Questions about the topic or our lab**  
為何要使用ssh，ssh is more flexible (no limit to one console)可以再深入講解嗎   

### Web framework like ruby on rails, django, etc.
* **Introduction**  
 所謂的框架就是制定好了一套規範和慣例，讓開發者在該架構下來進行開發。
 Ruby on Rails是使用Ruby這套開放原始碼、物件導向程式語言所開發的Web開發框架，主要用於開發資料庫網站應用程式。Rails是一套專業的開發 框架，採用了MVC(Model-View-Control)模式、內建支援單元測試和整合測試、支援Ajax和RESTful介面、ORM機制，以及支援各種最新的業界標準像是HTML5、JQuery等等功能。
 Django 是一個用 Python 所寫的高階網頁框架，它可以讓人快速的開發實用又乾淨的網頁。Django 原是兩年前因應某一個線上新聞網站的運作開發而成的，它的設計主要是為了能處理密集的新聞資料，以及讓網站開發者可以在最短的時間內看到網站開發的內容。Django 最重要就是可以讓你快速開發一個高效能及精緻的網站。 

* **Related parts of our lab**  
 此次lab要學習傳感器數據的採集與網路的融合，需要透過Web framework去架設出能整合的平台。
  
* **Questions about the topic or our lab**  
 透過lab5內容，對Web framework應用方面不清楚，希望能再提到深入點