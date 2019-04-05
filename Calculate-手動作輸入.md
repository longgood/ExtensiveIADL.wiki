分成動作類型，抬手角度。
動作方式定義在TUserAction,


對外溝通:
需要將各式的輸入方是做個一統，便利在Manager中與其他物件之間溝通。好處是所有的運算都放在CalManager內部。對外的溝通規格固定即可。
用在Manager的UpdateState內。
要有兩個功能。一個是持續呈現的(GetBodyActivity)。一個是只有答題時的正確性判斷(GetBodyInformation)。最後一個是當觸發了事件，後續的判斷。
input:Vector3
output:int


1. # 抬手角度
在cal子類中的TAction中分析，在CalManager中呼叫KinectManager.
GetHandAngle2Answer()
將左右手的角度輸入，加上參數取得選擇的答案。

其中，輸入的參數包括了
a.答案題數量
b.左右手一起，左手或是右手。

需要克服呼叫滑鼠的按鍵控制動作的虛擬傳遞。

2. # 動作輸入
所有動作分析都在TAction中完成。可以區分切平面矢狀平面冠狀平面等。
回傳的只有確認有沒有完成即可。

