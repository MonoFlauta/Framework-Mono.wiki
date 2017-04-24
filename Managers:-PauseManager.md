The PauseManager.as will help you to organize wich Movie Clips you want to stop when pausing and then reproduce them once the pause is gone.

## Initial set up
Just create an instance of it so you can use it. If you want, you can create an instance of it inside Mono.as so you can access it from anywhere. For example:

    package
    {
    import Mono.Managers.PauseManager;
    import Mono.Mono;
    import flash.display.Sprite;
           
          public class Main extends Sprite
          {      
                public static var mono:Mono;
                 
                public function Main()
                {
                      mono = new Mono(stage);
                      mono.pauseManager = new PauseManager();
                }
          }
    }

Now you will be able to access it from anywhere by accessing mono first.