Welcome to the 202001_phaser wiki!

Multiple Game Pages - this loads two game pages

branch: [rickatech-plat](https://github.com/summitps-denali/202001_phaser/tree/rickatech-plat)

Starts the introduction page [intro.js], which shows green background and just player sprite.  Pressing left or right arrow switches to the next game page [myGame2.js].

[[index.html](https://github.com/summitps-denali/202001_phaser/blob/rickatech-plat/myGame2/index.html)]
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

        //  Simple check for keyboard, press x to return to intro screen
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
