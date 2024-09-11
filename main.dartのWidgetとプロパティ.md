コード内の要素をWidgetとプロパティに分類すると、以下のようになります。

### Widget
***Flutterの基本的なUI構築要素で、視覚的な要素やレイアウトを表す***。

- ```MyApp``` : StatelessWidget のサブクラス
- ```MaterialApp``` : Flutterアプリ全体の構造を定義するWidget
- ```MyHomePage``` : StatefulWidget のサブクラス
- ```Scaffold``` : アプリの基本的なレイアウト構造を定義するWidget
- ```AppBar``` : アプリのタイトルバーを表すWidget
- ```Center``` : 子Widgetを中央に配置するレイアウト用のWidget
- ```Column``` : 子Widgetを縦方向に並べるレイアウト用のWidget
- ```Text``` : テキストを表示するWidget
- ```FloatingActionButton``` : 画面の右下に表示される浮き上がるボタンのWidget
- ```Icon``` : アイコンを表示するWidget


### プロパティ
Widgetの外観や動作を指定する値。プロパティは、各Widgetに対して特定の役割を持つ。

- ```title``` (MyApp クラスの MaterialApp プロパティ): アプリのタイトルを指定します。
- ```theme``` (MyApp クラスの MaterialApp プロパティ): アプリのテーマ設定を指定します。
- ```home``` (MyApp クラスの MaterialApp プロパティ): アプリのホーム画面として表示するWidgetを指定します。
- ```backgroundColor``` (AppBar クラスのプロパティ): アプリバーの背景色を指定します。
- ```mainAxisAlignment``` (Column クラスのプロパティ): 子Widgetを縦方向にどのように配置するかを指定します。
- ```style``` (Text クラスのプロパティ): テキストのスタイル（フォントサイズなど）を指定します。
- ```onPressed``` (FloatingActionButton クラスのプロパティ): ボタンが押されたときに呼び出される関数を指定します。
- ```tooltip``` (FloatingActionButton クラスのプロパティ): ボタンにマウスをホバーした際に表示されるツールチップテキストを指定します。
- ```child``` (FloatingActionButton クラスのプロパティ): ボタンに表示される子Widget（ここでは Icon）を指定します。
- ```colorScheme``` (ThemeData クラスのプロパティ): アプリ全体の色の配色を指定します。
- ```useMaterial3``` (ThemeData クラスのプロパティ): Material 3のデザインを使用するかどうかを指定します。

### まとめ
Widget: MyApp, MaterialApp, MyHomePage, Scaffold, AppBar, Center, Column, Text, FloatingActionButton, Icon
プロパティ: title, theme, home, backgroundColor, mainAxisAlignment, style, onPressed, tooltip, child, colorScheme, useMaterial3
