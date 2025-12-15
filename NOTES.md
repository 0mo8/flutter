## 1- Main Widget

### - Text Widget 
this widget use for showing or print text in app screen 
#### * Syntax

```dart
Text(
    value,
    // other proparties 
    style:TextStyle(
        //style proparties
    )    
)
```
#### Example & Props 
```dart
string LoremText = "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.";
Text(
    value,
    maxLines:2,
    overflow:TextOverflow.ellipsis, // this will term text and add ... [.clip, .ellipsis, .fade]
    textAlign: TextAlign.center, // take this value [.left, .right, .center, .justify, .start, .end]
s   oftWrap:false, // this will make text not broke if it overflow with content
    style:TextStyle(
        color:Colors.red,
        fontFamily: "Font Name", // we must define it in yaml file
        fontSize:10,
        fontWeight: FontWeight.w900, // take this values [bold , normal , .w100 , .... , .w900]
        fontStyle: FontStyle.italic, // take [italic , normal]
        letterSpacing:0, // Space between chars
        wordSpacing:0, // Space between lines
        height:5,     // Space between lines  
        decoration: TextDecoration.lineThrough,// takes this values [.underline, .overline, .lineThrough]
        shadows:[
            Shadow(
                offset: Offset(1, 3), // Position of shadow
                blurRadius: 20, // blur of shadow
                color: Colors.red // shadow color
            ),
        ]
    )    
)
```


### - Image Widget
there is 4 type of image wiget 

- Image.assets(path) : this use image from assets file 
- Images.network(imgUrl) : this use image from Url link
- Images.file(path) : this use image from system files or gallery
- Images.memory(Image Or File String) : this use for Base64 Image

#### * Syntax & Props
```dart
Image.network(
    ImgPath,
    width: 300,
    height: 500,
    color: Colors.red,
    colorBlendMode: BlendMode.softLight, // work as filters for images by adding color from color prop and this prop determined how color that select will effect on image , have many options
    fit:BoxFit.scaleDown, // takes this values [.cover, .contain, .fitWidth, .fitHeight, .fill]
    alignment: Alignment.center, // [.topCenter, .topLeft, .topRight, .center, centerLeft, centerRight, .bottomLeft, bottomCenter, bottomRight]
    matchTextDirection:true, // this option use in RTL & LTR to reverse image if we toggle screen direction
    repeat: ImageRepeat.noRepeat, // Repeat is usefully for make patterns [ .repeat, .noRepeat, .repeatX, .repeatY ]
    loadingBuilder : widget, // Build widget that showing during image loading 
    frameBuilder : widget, // Build widget for animation when image first showing 
    errorBuilder : widget, // Build widget that showing when load image filed  
)
```

### - Container Widget
this widget is as box that catch other items

#### * Syntax & Props 










#### *Colors In Flutter 
In flutter we have 2 builtin instance __Colors__ & __Color__

1- Colors: this instance include primary material & material accent color color ex.  
```dart
primary material;

Colors.red
Colors.pink
Colors.purple
Colors.deepPurple
Colors.indigo
Colors.blue
Colors.lightBlue
Colors.cyan
Colors.teal
Colors.green
Colors.lightGreen
Colors.lime
Colors.yellow
Colors.amber
Colors.orange
Colors.deepOrange
Colors.brown
Colors.grey
Colors.blueGrey
```
Colors.blueGrey.shade50 : Each one has shades [50, 100, 200, …, 900)]

#### material accent color color
```dart
Colors.redAccent
Colors.pinkAccent
Colors.purpleAccent
Colors.deepPurpleAccent
Colors.indigoAccent
Colors.blueAccent
Colors.lightBlueAccent
Colors.cyanAccent
Colors.tealAccent
Colors.greenAccent
Colors.lightGreenAccent
Colors.limeAccent
Colors.yellowAccent
Colors.amberAccent
Colors.orangeAccent
Colors.deepOrangeAccent
```
Colors.blueGrey.shade50 : Each one has shades [100, 200, 400, 700]


2- Color: this instance include main method that user for colors 

```dart
Color.fromRGBO(R,G,B,O) // Color.fromRGBO(0,0,0,0.5)
Color(0x80FF0000) // use for add custom value for color opacity : 0x this constant & FF for full opacity , 0x80HexCode this will be 80% Opacity
```


#### * Spacing in Fluters Padding & Margin 
Flutter has many options for inner space & outer space we will take about padding and same thing is execute in margin




.


