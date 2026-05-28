# 十、碰撞检测

碰撞检测是几乎所有游戏和所有游戏类型的关键组件。在一个没有碰撞检测的游戏中，物品、障碍物、角色和武器会在屏幕上四处移动，彼此漂浮而过，不会产生任何后果。

您的游戏代码需要能够确定屏幕上的对象是否相互接触或交叉。只有在你确定两个或更多的物体接触后，你才能对它们执行动作，比如施加伤害、停止运动、启动角色或摧毁一个物体。

## 使用基本碰撞检测

如果您正在创建一个角色面临静态障碍物(如地板和平台、屏幕边缘或台阶)的游戏，则基本碰撞检测非常有用。测试静态对象的位置时，可以使用常数值。例如，可以使用基本碰撞检测来确定角色何时完成跳跃并回到地面。这段代码可以放在单独的跳转方法中，或者放在`onTouchEvent()`中:

```java
previousJumpPos = posJump;

posJump += (float)(((Math.PI / 2) / .5) * PLAYER_RUN_SPEED);
if (posJump <= Math.PI)
        {
                goodguy. posY += 1.5 / .5 * .15 * PLAYER_RUN_SPEED;

        }else{
                goodguy. posY -=(Math.sin((double)posJump) - Math.sin((double)previousJumpPos))* 1.5;
                if (goodguy.y <= .75f){
                        playeraction = PLAYER_STAND;
                        goodguy. posY = .75f;
                }
        }
        goodguy. posX += PLAYER_RUN_SPEED;
        Matrix.translateM(RotationMatrix, 0, goodguy. posX, goodguy. posY, 0);
```

从屏幕边缘跑出来怎么办？如果您的游戏动作需要包含在一个屏幕中，并且`OpenGL ES`中的x轴已经被缩放到从0(最左边)到4(最右边)的范围内，您可以测试您的角色来阻止图像离开屏幕。

```java
if(goodguy.posX <= 0 )
{
//the player has reached the left edge of the screen
//correct the image's position and perform whatever action is necessary

goodguy. posX = 0;
}
```

如果您要测试与屏幕右边缘的碰撞，这个过程需要一个额外的步骤。`OpenGL ES`中字符的x位置代表图像的左下角。因此，如果您正在测试字符的图像是否遇到了屏幕的右侧，则在整个图像已经离开屏幕之前，字符在左下角的x位置不会到达屏幕的右边缘。

您可以通过将角色图像的大小添加到测试碰撞的if语句中来对此进行补偿:

```java
if(goodguy. posX +.25f >= 4 )
{
//the player has reached the right edge of the screen
//correct the image's position and perform whatever action is necessary

goodguy. posX = (4f - .25f);
```

}

碰撞检测的基本方法对于不太复杂的游戏逻辑是有效的，其中有许多静态对象，其大小和位置对于游戏循环来说是容易知道的。

如果你的游戏逻辑没有那么简单，你在处理多个移动的物品怎么办？

## 使用更强大的碰撞检测

为了实现一种更加健壮的碰撞检测形式，创建一个可以从你的游戏循环中调用的新方法。该方法将遍历屏幕上的所有活动项目，并确定是否有任何碰撞。

实现这种碰撞检测所需的关键字段是对象当前位置的x和y轴坐标，以及对象的状态。状态是指对象是否有资格被包括在碰撞检测中。这可以包括对象已经被破坏的标志，或者可能被测试的角色已经通电，允许他们在特定时间段内免于碰撞检测。

下面的代码描绘了一个版本的英雄职业，叫做敌人。该类中添加了三个公共值:x和y轴坐标各一个，用于跟踪角色的当前位置，还有一个布尔值，用于指示角色是否已被破坏。

# Enemy类实现

```java
public class Enemy {

   public float posY = 0;
   public float posX = 0;
   public bool isDestroyed = false;

   private final String vertexShaderCode =
        "uniform mat4 uMVPMatrix;" +
        "attribute vec4 vPosition;" +
        "attribute vec2 TexCoordIn;" +
        "varying vec2 TexCoordOut;" +
        "void main() {" +
        "  gl_Position = uMVPMatrix * vPosition;" +
        "  TexCoordOut = TexCoordIn;" +
        "}";

    private final String fragmentShaderCode =
        "precision mediump float;" +
        "uniform vec4 vColor;" +
        "uniform sampler2D TexCoordIn;" +
        "varying vec2 TexCoordOut;" +
        "void main() {" +
        "  gl_FragColor = texture2D(TexCoordIn, TexCoordOut);" +
        "}";

    private float texture[] = {
            0, 0,
            1f, 0,
            1f, 1f,
            0, 1f,
                           };

    private int[] textures = new int[1];
    private final FloatBuffer vertexBuffer;
    private final ShortBuffer drawListBuffer;
    private final FloatBuffer textureBuffer;
    private final int program;
    private int positionHandle;
    private int matrixHandle;

    static final int COORDS_PER_VERTEX = 3;
    static final int COORDS_PER_TEXTURE = 2;
    static float vertices[] = { -1f,  1f, 0.0,
                                -1f, -1f, 0.0,
                                 1f, -1f, 0.0,
                                 1f,  1f, 0.0 };

    private final short indices[] = { 0, 1, 2, 0, 2, 3 };

    private final int vertexStride = `COORDS_PER_VERTEX` * 4;
    public static int textureStride = `COORDS_PER_TEXTURE` * 4;

    public void `loadTexture`(int texture, Context context) {
              InputStream imagestream = context.getResources().openRawResource(texture);
              Bitmap bitmap = null;

              android.graphics.Matrix flip = new android.graphics.Matrix();
              flip.postScale(-1f, -1f);

              try {
                  bitmap = BitmapFactory.decodeStream(imagestream);
              }catch(Exception e){
              }finally {
                 try {
                         imagestream.close();
                         imagestream = null;
                 } catch (IOException e) {
                 }
              }

              GLES20.glGenTextures(1, textures, 0);
              GLES20.glBindTexture(GLES20.GL_TEXTURE_2D, textures[0]);

              GLES20.glTexParameterf(GLES20.GL_TEXTURE_2D,
                     GLES20.GL_TEXTURE_MIN_FILTER, GLES20.GL_NEAREST);
              GLES20.glTexParameterf(GLES20.GL_TEXTURE_2D,
                     GLES20.GL_TEXTURE_MAG_FILTER, GLES20.GL_LINEAR);

              GLES20.glTexParameterf(GLES20.GL_TEXTURE_2D,
                     GLES20.GL_TEXTURE_WRAP_S, GLES20.GL_REPEAT);
              GLES20.glTexParameterf(GLES20.GL_TEXTURE_2D,
                     GLES20.GL_TEXTURE_WRAP_T, GLES20.GL_REPEAT);

              GLUtils.texImage2D(GLES20.GL_TEXTURE_2D, 0, bitmap, 0);

              bitmap.recycle();
           }

    public `Enemy`() {
        ByteBuffer byteBuff = ByteBuffer.allocateDirect(
        byteBuff.order(ByteOrder.nativeOrder());
        vertexBuffer = byteBuff.asFloatBuffer();
        vertexBuffer.put(vertices);
        vertexBuffer.position(0);

        byteBuff = ByteBuffer.allocateDirect(texture.length * 4);
        byteBuff.order(ByteOrder.nativeOrder());
            textureBuffer = byteBuff.asFloatBuffer();
            textureBuffer.put(texture);
            textureBuffer.position(0);

        ByteBuffer indexBuffer = ByteBuffer.allocateDirect(
        indexBuffer.order(ByteOrder.nativeOrder());
        drawListBuffer = indexBuffer.asShortBuffer();
        drawListBuffer.put(indices);
        drawListBuffer.position(0);

        int vertexShader = `SBGGameRenderer.loadShader`(GLES20.GL_VERTEX_SHADER,
                                                   vertexShaderCode);
        int fragmentShader = `SBGGameRenderer.loadShader`(GLES20.GL_FRAGMENT_SHADER,
                                                     fragmentShaderCode);

        program = GLES20.glCreateProgram();
        GLES20.glAttachShader(program, vertexShader);
        GLES20.glAttachShader(program, fragmentShader);
        GLES20.glLinkProgram(program);
    }

    public void `draw`(float[] matrix) {
        GLES20.glUseProgram(program);

        positionHandle = GLES20.glGetAttribLocation(program, "vPosition");
        GLES20.glEnableVertexAttribArray(positionHandle);

        int vsTextureCoord = GLES20.glGetAttribLocation(program, "TexCoordIn");

        GLES20.glVertexAttribPointer(positionHandle, COORDS_PER_VERTEX,
                                     GLES20.GL_FLOAT, false,
                                     vertexStride, vertexBuffer);
        GLES20.glVertexAttribPointer(vsTextureCoord, COORDS_PER_TEXTURE,
                GLES20.GL_FLOAT, false,
                textureStride, textureBuffer);
        GLES20.glEnableVertexAttribArray(vsTextureCoord);
        GLES20.glActiveTexture(GLES20.GL_TEXTURE0);
        GLES20.glBindTexture(GLES20.GL_TEXTURE_2D, textures[0]);
        int fsTexture = GLES20.glGetUniformLocation(program, "TexCoordOut");
                GLES20.glUniform1i(fsTexture, 0);

        matrixHandle = GLES20.glGetUniformLocation(program, "uMVPMatrix");
        GLES20.glUniformMatrix4fv(matrixHandle, 1, false, matrix, 0);

        GLES20.glDrawElements(GLES20.GL_TRIANGLES, drawOrder.length,
                              GLES20.GL_UNSIGNED_SHORT, drawListBuffer);

        GLES20.glDisableVertexAttribArray(positionHandle);
    }
}
```

现在，构建一个新的类，可以从游戏循环中调用它来查看这个敌人是否撞上了另一个物体，就像英雄发射的导弹一样。完成碰撞测试最简单的方法是在内存中创建一个包围每个活动对象的边界框，然后测试任何两个对象的边界框的边缘是否碰撞。为什么选择包围盒？测试直线（如长方体）比计算复杂形状的真实边缘更容易。此外，游戏中的物体通常会碰撞得如此之快，以至于眼睛无法察觉到碰撞发生在距离实际物体的可见边界不到一毫米的地方。

通过向对象的当前 `x` 和 `y` 坐标位置添加大小（以坐标为单位）来创建边界框。这意味着在坐标轴上缩放到 0.25 平方的对象将具有从 `x` 到 (`x` + 0.25) 和从 `y` 到 (`y` + 0.25) 的边界框。任何进入那个空间的东西都会与那个物体相撞。在本例中，要测试碰撞，只需检查另一个对象的边界框是否包含介于 (`x` 到 (`x` + 0.25)) 和 (`y` 到 (`y` + 0.25)) 之间的点。如果是这样，那两个物体相撞了。

在下面的代码示例中，正在发射的镜头有一个 0.25 坐标值的边界框，而敌人有一个 1 坐标值的边界框。

下面的代码假设英雄可以一次在屏幕上发射多达四发子弹，这意味着有可能有四个物体会被敌人击中：

```java
private void detectCollisions(){
    for (int y = 1; y < 4; y ++){ //loop through the 4 potential shots in the array
        if (playerFire[y].shotFired){ //only test the shots that are currently active
            if(!enemy.isDestroyed){ //only test the shot against the enemy if it is not already destroyed
                //test for the collision
                if (((playerFire[y].posY  >= enemy.posY
                    && playerFire[y].posY <= enemy.posY + 1f )  ||
                    (playerFire[y].posY +.25f  >= enemy.posY
                    && playerFire[y].posY + .25f <= enemy.posY + 1f )) &&
                    ((playerFire[y].posX >= enemy.posX
                    && playerFire[y].posX <= enemy.posX + 1f) ||
                    (playerFire[y].posX + .25f >= enemy.posX
                    && playerFire[y].posX + 25f <= enemy.posX + 1f ))){

                    //collision detected between enemy and a shot

                    }
            }
        }
    }
}
```

这种方法在检测一轮射击和单个敌人之间的碰撞时效果很好。要测试一轮射击和众多敌人之间的碰撞，您需要稍微修改该方法，以循环通过您的敌人阵列：

```java
private void detectCollisions(){
    for (int y = 1; y < 4; y ++){
        if (playerFire[y].shotFired){
            //assumes you have an array of 10 enemies
            for (int x = 1; x < 10; x++ ){
                if(!enemies[x].isDestroyed){
                    if (((playerFire[y].posY  >= enemies[x].posY &&
                    playerFire[y].posY <= enemies[x].posY + 1f )  ||
                    (playerFire[y].posY +.25f  >= enemies[x].posY &&
                    playerFire[y].posY + .25f <= enemies[x].posY + 1f )) &&
                    ((playerFire[y].posX >= enemies[x].posX &&
                    playerFire[y].posX <= enemies[x].posX + 1f) ||
                    (playerFire[y].posX + .25f >= enemies[x].posX  &&
                    playerFire[y].posX + 25f <= enemies[x].posX + 1f ))){

                    //collision detected between enemy and a shot

                    }
                }
            }
        }
    }
}
```

这种碰撞检测方法将帮助您测试游戏中多个对象的边界框之间的碰撞。

我希望你已经发现这本迷你书中的概念是有用的。虽然我们没能从头到尾涵盖完整的游戏开发过程，但是大量的信息已经被塞进了这些页面。你可以从本书的 GitHub 网站 [https://github.com/jfdimarzio/AndroidStudioGameDev](https://github.com/jfdimarzio/AndroidStudioGameDev) 随意下载代码。