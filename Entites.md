## Entities
this library has a Class called Entity and it is used to create different shapes.



``` java
public class example extends Game {

	public static void main(String[] args) {
		new example();
	}
	
	Rect rect;

	@Override
	public void setup() {
		// TODO Auto-generated method stub
		setBackgroundColor(new Vector4f(1));
		
		rect=new Rect(new Position(0, 0, 100), new Material(new Vector4f(0,0,0,1), 1, 1));
	}

	@Override
	public void update() {
                //the Renderer is a Class that is used to render things to the screen.
		getRenderer().bindShader();
		getRenderer().init();
		getRenderer().render(getCamera(), rect);
		
	}

}


```