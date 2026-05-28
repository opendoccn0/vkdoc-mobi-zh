# 九、游戏内的运动

在前一章中，你看到了几种检测玩家是否与屏幕交互的方法。在这一章中，你将让你的角色对那个动作做出反应。让我们再来看看来自第七章的英雄职业。

英雄级的是一艘宇宙飞船，玩家可以在屏幕上四处移动。在屏幕上移动图像将会比听起来更容易。当画出英雄时，你需要做的就是在转换矩阵中增加（或减少）一个值。在这种情况下，您只更新了一个值，因为您将只在一个轴上移动船只。如果你在两个轴上移动船，你需要更新矩阵中的两个值。

让我们首先为名为`heroMove`的`float`的`GameRenderer`类添加一个getter和setter。这个浮标跟踪船应该移动多少：

```java
float heroMove = 0;
public void setHeroMove(float movement){
    heroMove = movement;
}
public float getHeroMove(){
    return heroMove;
}
```

现在，使用游戏视图中`onTouchEvent()`的getter和setter更新`heroMove` float。对于这个例子，我选择了一个简单的`onTouchEvent()`。它只检测玩家触摸了屏幕的左侧或右侧：

```java
public boolean onTouchEvent(MotionEvent e) {

        float x = e.getX();
        switch (e.getAction()) {
            case MotionEvent.ACTION_DOWN:

                if (x < getWidth() / 2) {
                 gameRenderer.setHeroMove(gameRenderer.getHeroMove() + .1f);
                }

                if (x > getWidth() /2){
                gameRenderer.setHeroMove(gameRenderer.getHeroMove() - .1f);

                }
        }

        return true;
    }
}
```

每次玩家触摸屏幕时，`heroMove` float都会更新。让我们通过修改游戏玩家中的变换矩阵来更新英雄的位置：

```java
public void onDrawFrame(GL10 unused) {
    float[] matrix = new float[16];

    GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT | GLES20.GL_DEPTH_BUFFER_BIT);

    Matrix.setLookAtM(mViewMatrix, 0, 0, 0, -3, 0f, 0f, 0f, 0f, 1.0f, 0.0f);

    Matrix.multiplyMM(mMVPMatrix, 0, mProjectionMatrix, 0, mViewMatrix, 0);

    starfield.draw(mMVPMatrix, starfieldScroll);

    GLES20.glEnable(GLES20.GL_BLEND);
    GLES20.glBlendFunc(GLES20.GL_SRC_ALPHA, GLES20.GL_ONE_MINUS_SRC_ALPHA);

    //debris.draw(mMVPMatrix, debrisScroll);
    Matrix.setIdentityM(mTranslationMatrix,0);
    Matrix.translateM(mTranslationMatrix, 0,heroMove,-.5f,0);

    Matrix.multiplyMM(matrix, 0, mMVPMatrix, 0, mTranslationMatrix, 0);

    hero.draw(matrix,0,0);

    GLES20.glDisable(GLES20.GL_BLEND);

    if(starfieldScroll == Float.MAX_VALUE){
        starfieldScroll = 0;
    }
    if(debrisScroll == Float.MAX_VALUE){
        debrisScroll = 0;
    }
    starfieldScroll += .001;
    debrisScroll += .01;

}
```

`float heroMove`乘以平移矩阵，在x轴上移动图像。在这个例子中，y轴上有一个硬编码值`-.5f`，用于将船只保持在屏幕底部。然而，如果你也想在y轴上移动船只，你可以简单地创建另一个浮动，并把它放在`-.5f`的位置。

在这本迷你书的最后一章，你会看到一些碰撞检测的解决方案。