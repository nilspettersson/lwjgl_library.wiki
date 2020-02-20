# Window
The window will be fullscreen as default. you can change the window in the setup function.

```java
package testing;

import niles.lwjgl.loop.Game;

public class example extends Game {

	public static void main(String[] args) {
                //in the main method you need to call constructor to build the window.
		new example();
	}
	@Override
	public void setup() {
               //the setup will only run 1 time
	}
	@Override
	public void update() {
              //update will run every frame. here you draw graphics.
	}
}
```


```java
	@Override
	public void setup() {
               //this will change color of background.
               setBackgroundColor(new Vector4f(1));
	}
```

