### Focus a view with title
```java
new FancyShowCaseView.Builder(this)
        .focusOn(view)
        .title("Focus on View")
        .showOnce("fancy1")
        .build()
        .show();
```

### Rounded Rectangle Focus
```java
new FancyShowCaseView.Builder(this)
        .focusOn(view)
        .title("Rounded Rectangle Focus")
        .showOnce("fancy2")
        .focusShape(FocusShape.ROUNDED_RECTANGLE)
        .roundRectRadius(90)
        .build()
        .show();
```
### Show without focusing a view
```java
new FancyShowCaseView.Builder(this)
        .title("Show without focusing a view")
        .showOnce("fancy3")
        .build()
        .show();
```
### Always show
```java
new FancyShowCaseView.Builder(this)
        .focusOn(view)
        .title("Focus on View")
        .build()
        .show();
```
