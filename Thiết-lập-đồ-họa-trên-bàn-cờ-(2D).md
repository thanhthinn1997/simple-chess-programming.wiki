# Thiết lập đồ họa trên bàn cờ (2D)

Ở trang này sẽ giải thích cơ bản về phần đồ họa của bàn cờ vua trên 2D như thế nào, để phục vụ tốt hơn cho việc xây dựng thuật toán Minimax.

**Mục lục**

1. [Bàn cờ](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#b%C3%A0n-c%E1%BB%9D)
2. [Quân cờ](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#qu%C3%A2n-c%E1%BB%9D)
3. [Common](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#common)
4. [Các class quân cờ: King, Queen, Bishop, Knight, Castle, Pawn](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#c%C3%A1c-class-qu%C3%A2n-c%E1%BB%9D-king-queen-bishop-knight-castle-pawn)
5. [Form](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#form)
6. [Chess](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#chess)
7. [ChessSquare : Button](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#chesssquare--button)
8. [Contributors](https://github.com/thanhthinn1997/simple-chess-programming/wiki/Thi%E1%BA%BFt-l%E1%BA%ADp-%C4%91%E1%BB%93-h%E1%BB%8Da-tr%C3%AAn-b%C3%A0n-c%E1%BB%9D-(2D)#contributors)

***

## Bàn cờ

Bàn cờ gồm 64 ô cờ, tất cả được thừa kế từ lớp button có sẵn trong **C#**. ( đọc thêm về _button_ ), ta dùng những _properties_ của _button_ như _image_, _backcolor_, _OnClick_, v.v đã có sẵn. Thực chất bàn cờ là một loạt các _button_ được xếp cạnh nhau, mỗi ô cờ là một _button_.

Tại đây khởi tạo những cái cần thiết để thiết lập nên một bàn cờ bao gồm: 

-	`row`, `col` : để xác định vị trí quân cờ
-	`quân cờ _ Chess` : được gọi từ lớp _Chess_, dùng để xác định ô cờ đó chưa quân cờ nào hay không
-	`màu quân cờ trên ô cờ` : liên quan đến lúc thay đổi lượt đi cho từng team
-	`ChessSquare -> Constructer` : dùng để khởi tạo 1 bàn cờ ( chỉ gồm các ô với màu đan xen nhau )
-	`BackChessBoard`  : dùng để trả lại _backcolor_ của toàn bộ ô cờ như ban đầu 

Method:

-	`OnClick` : hàm này được _override_ để tất cả những quân cờ đều dung được
-	`ChangeTurn` : thiết lập lượt đi cho hai team, lần lượt từng team một

## Quân cờ

Chứa các thuộc tính của một quân cờ, được lớp bàn cờ gọi đến khi muốn xác định ô cờ đó có chưa cờ hay _null_. Các thuộc tính bao gồm:

-	`ColorTeam` : kiểu dữ liệu sẽ được dùng _enum_, dùng định quân cờ thuộc team trắng hay đen
-	`IsDie` : kiểm tra quân cờ sống hay chết
-	`Team` : nhận giá trị của từng quân cờ để so sánh với _ColorTeam_ xem thuộc team nào
-	`isKing` : kiểm tra xem quân cờ có phải quân tướng hay không ( check _endgame_ )

Method:

-	`FindWay` : hàm này được viết dưới dạng hàm ảo, để các quân cờ thừa kế từ lớp _Chess_ này có thể _override_ lại, vì mỗi quân cờ có cách đi khác nhau nhưng đều có chung một bước là khi click vào quân cờ, nó sẽ show ra đường đi và những quân có thể ăn

## Common

Đây là _class_ lưu những biến toàn cục, giúp các lớp khi thực hiện có thể gọi đến các biến trong common 1 cách dễ dàng. Các _properties_ gồm:

-	`IsSelected` : kiểu bool. Trạng thái ban đầu của chuột là chưa select -> gán = _false_. Sau khi được click 1 lần lập tức chuyển thành _true_
-	`IsTurn` : dùng để kiểm ta lượt đi của 2 team sao cho đi lần lượt từng team một
-	`ChessSquare[,] Board` : khai báo một cái bàn cờ là _Board_ có kiểu là _ChessSquare_ mà ta đã định nghĩa 
-	`List<ChessSquare> tên list` : ta cần dùng 2 list để lưu các vị trí mà một quân cờ có thể di chuyển, những quân cờ mà nó có thể ăn được, mỗi phần tử trong list sẽ lưu giá trị chính là một vị trí trên bàn cờ theo cách mà ta định nghĩa list
-	`RowSelected + ColSelected` : ban đầu sẽ được gán `gt = -1`, thực chất ta dùng 2 biến này để lưu lại vị trí của quân cờ được chọn, để sau khi di chuyển hay làm những hành động khác, ta vẫn có thể diều chỉnh được _backcolor_ của ô cờ trước đó select ( để hiểu thì tưởng tượng, khi click vào 1 ô cờ, ô cờ đó sẽ có _backcolor – violet_ để biểu thị nó vừa được select, tuy nhiên sau đó lại click vào một ô khác không nằm trong đường đi hay có thể ăn được, _backcolor_ của ô cờ đó lập tức phải trả lại màu mà ban đầu nó có )
-	`OldBackGround` : Chính là dùng _RowSelected + ColSelected_ để keep _backcolor_ của 1 ô cờ, trường hợp không di chuyển thì ô cờ đó phải trả lại _backcolor_ ban đầu

     > Còn tại sao không keep backcolor của những ô có thể di chuyển? Tại vì những ô có thể di chuyển được ta lại không đổi backcolor mà dùng 1 image chèn vào ô cờ đó, nên sau khi di chuyển thì chỉ cần hide image trên đường đi đó là ok.

## Các class quân cờ: _King, Queen, Bishop, Knight, Castle, Pawn_

Tất cả các lớp này đều thừa kế class _Chess_, có các giá trị để xác định của 1 quân cờ. Tuy nhiên hàm _FindWay_ mà mỗi lớp thùa kế sẽ được thiết kế khác nhau, bởi vì mỗi quân cờ có đường đi khác nhau.

***

## Form

Đây là nơi bắt đầu của C#. tại đây ta sẽ quản lí các toolbox xuất hiện trên form bao gồm cả các button. 

-	Hàm `frmChessKing_Load` : trước tiên ta cần load lên 1 bàn cờ chỉ gồm các ô màu xếp xen kẽ. Mỗi ô cờ là một button, có location, có image. 

![ ](http://i.imgur.com/kWh5j6h.png)
     
   _VD: mỗi ChessSquare chính là một button nên khi load, ta cần đặt nó trong vòng for và new nó sau mỗi lần._

-	Ta dùng một button play để bắt đầu ván cờ, load các quân cờ lên trên bàn cờ. Sự kiện _bntPlay_ thực hiện cũng là lúc các quân cờ được load lên bằng cách load image cho các button. Tuy nhiên ngoài load image cho button, ta còn cần thiết lập vào button đó các _Chess_ tương ứng của từng quân cờ.

![](http://imgur.com/Cmb78Bc.png)

Lí do phải dùng biến tạm `tempChess`: mỗi quân cờ trên bàn cờ đều cần có những thuộc tính của _chess_ để đảm bảo tính chất của 1 quân cờ, tuy nhiên có nhiều kiểu như _king, queen_, v.v. nên khi load ta cũng cần xác định loại cờ cho quân cờ bằng việc new quân cờ đó. Những quân cờ cùng loại thì ta có thể góp chung lại. Có bao nhiêu quân cờ thì ta cần new bấy nhiêu lần để đảm bảo rằng ta có nhiêu đó quân cờ . Và để giảm bộ nhớ thì ta chỉ và nên dùng 1 biến _tempChess_ duy nhất cho tất cả các quân cờ, chỉ khác nhau ở việc new mà thôi.

-	`Delegate` : Một _delegate_ có thể được dùng để tạo một bao đóng (encapsulation) cho bất kì phương thức nào, miễn là nó phù hợp (kiểu trả về, tham số). Là một _“đại sứ”_, _delegate_ có thể triệu gọi phương thức bất kì nơi nào: từ đối tượng này đến đối tượng kia, từ thread này sang thread kia, v.v. Đây là đặc điểm chính của delegate, bạn sẽ cần nhớ lại điều này khi giải quyết các vấn đề thường gặp như truyền dữ liệu giữa hai Form. Delegate nói về mặt nào đó nó tương tự như con trỏ hàm trong C++.

Ta sử dụng để truyền dữ liệu qua lại giữa Form và lớp bàn cờ, vì 2 form này thực chất không có mối liên hệ nào nên cần sử dụng delegate.

![](http://imgur.com/fcDHhOn.png)

Trong form, ta khai báo delegate với kiểu void, sau đó tại ChessSquare - là class được trao đổi thông tin với form, được khai báo hàm:

````c#
public FindWayAction findWayAction;
````

Trong form,ta thấy có OnAction, nhằm refresh lại bàn cờ mỗi khi có thay đổi sau khi findway.

## Chess

Lớp bao gồm các thể hiện của 1 quân cờ;

````c#
enum ColorTeam  
{  
    None,  
    White,  
    Black,  
};
````
Các màu của quân cờ bào gồm trắng, đen và không màu 

````c#
private int team = (int)ColorTeam.None;

    public int Team
    {
        get
        {
            return team;
        }
        set
        {
            team = value;
        }
    }
````

Ta dùng hàm get set để set màu cho 1 quân cờ. khi khởi tạo giá trị thì được gán bằng none, khi bắt đầu khởi tạo quân cờ trên bàn cờ thì sẽ dùng hàm này để gán team cho quân cờ.

````c#
private bool isKing = false;
    public bool IsKing
    {
        get
        {
            return isKing;
        }
        set
        {
            return isKing = value;
        }
    }
````

Hàm trên dùng để kiểm tra quân cờ đó có phải là quân tướng hay không? Dùng để check end game. isKing sẽ được sử dụng trong lớp King.

````c#
public virtual void FindWay(ref ChessSquare[,] board, int row, int col)
{

}
````

Hàm ảo cho phép tất cả những quân cờ kế thừa lớp Chess được phép sử dụng để tìm đường đi, cho phép nhập vào tham chiếu ref một bàn cờ, cột và dòng, điều này cho phép quân cờ nó biết chính xác nó đang đứng ở vị trí nào trên bàn cờ. đặc biết ta truyền tham chiếu để sau khi thay đổi về vị trí, nó sẽ thay đổi hẳn ở trong vùng nhớ chứ không phải thao tác bên trên.

## ChessSquare : Button

````c#
enum ColorTeam  
{  
    None,  
    White,  
    Black,  
};
````

Định team cho quân cờ, tương tự như trong class Chess, nhưng vì trong ChessSquare không hề kế thừa Chess mà kế thừa Button, nên phải khai báo cho nó để định team cho quân cờ.

````c#
private Chess chess;
public Chess Chess
{
    get
    {
        return chess;
    }
    set
    {
        chess = value;
    }
}
````

Hàm set get để thể hiện trên ô cờ có phải là 1 quân cờ hay không, ngoài image,backcolor thì cần có Chess để biết rằng đó có 1 quân cờ

````c#
private int row;
public int Row
{
    get
    {
        return row;
    }
    set
    {
        row = value;
    }
}

private int col;
public int Col
{
    get
    {
        return col;
    }
    set
    {
        col = value;
    }
}
````

Set get cho row và col để lưu lại được vị trí của ô cờ trong mảng 2 chiều, bởi bàn cờ là một mảng 2 chiều được sắp xếp, ỗi ô cờ là 1 button, vậy nên phải có giá trị row col, khi cần get vị trí 1 ô thì chỉ cần get Board[row][col] là ok.

Ta cũng biết rằng mối ô cờ là một button, nhưng cần phải chỉnh sửa 1 số thuộc tính của button để phù hợp với ô cờ, chẳng hạn như size, không phải lúc nào button cũng có size n.n như hình vuông, đó chính là lí do phải chỉnh sửa một số thuộc tính, ngay trong constructer của class này.

````c#
public ChessSquare()
{
    //change properties of button
    this.Size = new.System.Drawing.Size(60, 60);
    this.FlatStyle = FlatStyle.Flat;
    this.FlatAppearance.BorderSize = 0;
}

Trong ChessSquare này có một hàm được override để sử dụng cho tất cả quân cờ, đó là sự kiện OnClick của một Button.

````c#
protected override void OnClick(EventArgs e);
````

Trong hàm này, ta sẽ viết các sự kiện, các action cho một quân cờ, một ô cờ khi được click vào, Có cờ thì làm gì? Không cờ thì làm gì? Nếu Click lần thứ 2 vào một ô thì khi nào nó sẽ di chuyển, khi nào không?... lượt đi của 2 team? Làm sao để nó đi lần lượt?

Ta có thể viết trong OnClick 1 số dòng lệnh để xác định lượt đi của quân cờ, sao cho quân trằng -> đen -> trắng… không có trường hợp 2 quân cùng màu được đi liên tiếp. Sau đó trong mỗi lần thay đổi, ta sẽ gọi đến hàm ChangeTurn() để thực hiện những công việc của một quân cờ.
 
````c#
if (Common.isTurn % 2 ==0)
{
    if (Common.isSelectedSquare == false)
    {
        if (this.Chess.Team == (int)ColorTeam.White)
        {
            this.ChangeTurn();
        }
        else return;
    }
    else
    {
        this.ChangeTurn();
    }
}
else
{
    if (Common.isSelectedSquare == false)
    {
        if (this.Chess.Team == (int)ColorTeam.Black)
        {
            this.ChangeTurn();
        }
        else return;
    }
    else
    {
        this.ChangeTurn();
    }
}
````

***

## Contributors

- Ý tưởng và hiện thực hóa bởi [HangNguyen2212](https://github.com/HangNguyen2212)