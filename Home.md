Welcome to the 202001_phaser wiki!

# Multiple Game Pages - this loads two game pages

branch: [rickatech-plat](https://github.com/summitps-denali/202001_phaser/tree/rickatech-plat)

Starts the introduction page [intro.js], which shows green background and just player sprite.  Press s switches to the next game page [myGame2.js].

[[index.html](https://github.com/summitps-denali/202001_phaser/blob/rickatech-plat/myGame2/index.html)]
```<!doctype html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8" />
    <title>Phaser - Making your first game, part 9</title>
    <script src="//cdn.jsdelivr.net/phaser/2.2.2/phaser.min.js"></script>
    <style type="text/css">
        body {
            margin: 0;
        }
    </style>
</head>
<body>

<script>
/*  global Phaser  - setup initial game display  */
var game = new Phaser.Game(800, 600, Phaser.AUTO, '');
var game_state = {}
</script>

<!--  load discrete game pages  -->
<script type="text/javascript" src="intro.js"></script>
<script type="text/javascript" src="myGame2.js"></script>
<script>

/*  global game - start game!  */
game.state.start('intro');
</script>

</body>
</html>
```

[[intro.js](https://github.com/summitps-denali/202001_phaser/blob/rickatech-plat/myGame2/intro.js)]
```/*  global this, game, game_state, Phaser  */

game_state.intro = function() {};

game_state.intro.prototype = {

    preload: function() {
    },

    create: function() {
        game.stage.backgroundColor = '#009800';

        this.text = game.add.text(
            20, 20,
            's: start\nx: quit', {
              fontSize: '32px',
              fill: '#000'
            }
        );

        //  Simple check for keyboard, press s switch to main game screen
        game.input.keyboard.onPressCallback = function(e) {
            console.log("key pressed: ", e);
            if (e == 's') {
                //  disable keyboard callback
                game.input.keyboard.onPressCallback = null;
                game.state.start('main');
            }
        }

    },

    update: function() {
    }

};

game.state.add('intro', game_state.intro);
```

# Playing Audio

Modern web browsers allow loading and playing audio files with just a few lines of javascript code.  The real challenge is finding a freely distributable mp3 (or other web friendly audio format) file to upload to your development environment, then adjust your code to use.


```
const duckSound = new Audio();
duckSound.src = "assets/duckQuack.mp3";
duckSound.play(1);
```


