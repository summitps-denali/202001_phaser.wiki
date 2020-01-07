Welcome to the 202001_phaser wiki!

Multiple Game Pages - this loads two game pages

branch: [rickatech-plat](https://github.com/summitps-shasta/201911_phaser/tree/rickatech-plat)

Starts the introduction page [intro.js], which shows green background and just player sprite.  Pressing left or right arrow switches to the next game page [myGame2.js].

[[index.html](https://github.com/summitps-shasta/201911_phaser/blob/rickatech-plat/myGame2/index.html)]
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

[[intro.js](https://github.com/summitps-shasta/201911_phaser/blob/rickatech-plat/myGame2/intro.js)]
```/*  global this, game, game_state, Phaser  */

game_state.intro = function() {};

game_state.intro.prototype = {

    preload: function() {
        game.load.image('player', 'assets/player.png');
    },

    create: function() {
        game.stage.backgroundColor = '#009800';

        this.player = game.add.sprite(200, 400, 'player');
        game.physics.arcade.enable(this.player);
        this.player.enableBody = true;
        this.player.body.immovable = true;
        this.left = game.input.keyboard.addKey(Phaser.Keyboard.LEFT);
        this.right = game.input.keyboard.addKey(Phaser.Keyboard.RIGHT);
    },

    update: function() {
        if (this.left.isDown) {
            game.state.start('main');
            //  alert('down');
        }
        else if (this.right.isDown) {
            game.state.start('main');
            //  alert('down');
        }
    }

};

game.state.add('intro', game_state.intro);
```
