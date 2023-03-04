Responsible for configuring animations and has the following information:

* Array of characters' objects where each object consists of:
    1. `name`: the character name
    2. `comment`: cause json files don't allow comments so this is used instead and it is optional of course
    3. `animations`: array of objects explaining the animation information and each object contains:

        a. `file`: name of the file containing the sprite sheet for the animation that this element/object represents

        b. `nFrames`: number of frames this animation contains (or number of moves in the sprite sheet)

        c. `holdTime`: the time to hold a frame of this animation until swapping to the next one (of course if we reach last one we cycle to first again)

       d. `scale`: some sprite sheets contain smaller or bigger sprites than needed for the sizes of the game so we scale it using this array of 2 elements [scale on x, scale on y]. Also, it can be larger than 1 for bigger case and less than 1 for smaller case (of course larger than 0)

       e. `cut`: some sprite sheets need to be cut also because having more than the character body will affect the physics bounding box and will make collisions not work efficiently although in terms of rendering extra empty space does not affect. It is an array of form [cut from up, cut from right, cut from down, cut from left] (in order of clockwise order starting from top) and these values have the float type and should be non-negative.

       f. `reverse`: some sprites need to be reveresed for example if we have walking sprite we need to reverse it go get walking animation in the opposite direction and no need to store another file because we can basically use SFML library functions to do it inside the code to the loaded image and save disk space. The array has 2 elements of form [reverse on X, reverse on Y] where both are bool values.


