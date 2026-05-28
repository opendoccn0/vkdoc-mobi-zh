# 六、OpenGL ES 和多边形

OpenGL for Embedded Systems (OpenGL ES) 是一个开源图形 API，与 Android SDK 打包在一起。虽然在使用核心 Android 调用时对图形的支持有限，但如果不使用 OpenGL ES，创建一个完整的游戏将是极其困难的——如果不是不可能的话。核心 Android 显卡调用缓慢而笨拙，除了少数例外，不应该用于游戏。这就是 OpenGL ES 的用武之地。

自平台诞生之初，OpenGL ES 就以这样或那样的形式包含在 Android 中。在 Android 的早期版本中，OpenGL ES 的实现是 OpenGL ES 1 的受限版本。随着 Android 的发展和 Android 版本的成熟，更多功能丰富的 OpenGL ES 实现被添加进来。Android Jelly Bean through Marshmallow 开发者可以使用强大的 OpenGL ES 2 进行游戏开发。

那么 OpenGL ES 到底为你做了什么，又是怎么做到的呢？让我们找出答案。

## 了解 OpenGL ES 如何与 Android 一起工作

Open GL ES 与图形硬件的通信方式比核心 Android 调用更直接。这意味着您将数据直接发送到负责处理数据的硬件。核心 Android 调用在到达图形硬件之前必须通过核心 Android 进程、线程和解释器。为 Android 平台编写的游戏只能通过直接与图形处理单元 (GPU) 通信来实现可接受的速度和可玩性。

当前版本的 Android 能够使用 OpenGL ES 1 或 OpenGL ES 2 调用，有些能够使用 OpenGL ES 3。不同版本之间有很大的差异，你使用哪个版本在决定谁可以运行你的游戏方面起着重要作用。

虽然 Android 从 4.3 版本开始就支持 OpenGL ES 3，但是实现能够使用 OpenGL ES 3 的特定硬件取决于手机制造商。截至本书撰写之时，只有这些手机具有与 OpenGL ES 3 兼容的硬件:
*   Nexus 7 (2013 年)
*   Nexus 4
*   网络 5
*   Nexus 10
*   HTC 蝴蝶 S
*   HTC One/One Max
*   LG G2
*   LG G Pad 8.3
*   三星 Galaxy S4 (骁龙版)
*   三星 Galaxy S5
*   三星 Galaxy 注 3
*   三星 Galaxy Note 10.1 (2014 版)
*   索尼体验 m
*   索尼 Z/ZL 体验
*   索尼 Z1 体验
*   索尼超级 z 体验
*   索尼体验平板电脑 z

本书中的代码，以及从本书的 GitHub 资源库中获得的代码，利用 OpenGL ES 2 在硬件方面为您提供了最广泛的应用。

决定哪些手机可以运行哪些版本的 OpenGL 的硬件差异在于 GPU。较新的设备具有使用着色器的 GPU。着色器仍然是一种专门的硬件，但它比它的前身固定函数流水线灵活得多。OpenGL ES 2 和 3 通过使用一种称为 OpenGL 着色语言 (GLSL) 的编程语言来与着色器一起工作，以执行任意数量的可编程任务。

## 使用着色器

一个*着色器* 是一个软件实现的助手，用着色器语言编写，执行以前由固定功能硬件处理的所有功能。OpenGL ES 2 与两种类型的着色器一起工作:顶点着色器和片段着色器。

### 顶点着色器

一个*顶点着色器* 对顶点执行功能，如顶点的颜色、位置和纹理的变换。着色器在传递给它的每个顶点上运行。这意味着，如果你有一个由 256 个顶点组成的形状，顶点着色器将在每个顶点上运行。

顶点可大可小。然而，在所有情况下，顶点都由许多像素组成。顶点着色器以相同的方式处理单个顶点中的所有像素。单个顶点内的所有像素被视为单个实体。当顶点着色器完成时，它将顶点向下游传递到光栅化器，然后传递到片段着色器。

### 片段着色器

顶点着色器处理整个顶点的数据，*片段着色器*——有时也称为像素着色器——处理每个像素。片段着色器对光照、阴影、雾、颜色和其他影响顶点中单个像素的事物进行计算。渐变和光照的处理是在像素级别上执行的，因为它们可以跨顶点不同地应用。

## 设置你的游戏循环

前一章简要讨论了游戏循环的作用。是时候建立一个了。

到本章结束时，你的项目中应该有四个新的类: `MainActivity` 、 `GameView` 、 `GameRenderer` 和 `Starfield` 。

**注意** 如果由于在第二章中创建了您的项目，您的项目还没有一个主活动，继续添加一个(也可以从本书的 GitHub 的 [`github.com/jfdimarzio/AndroidStudioGameDev`](https://github.com/jfdimarzio/AndroidStudioGameDev) 中获得)。

将 `MainActivity` 设置成这样:
```java
public class MainActivity extends AppCompatActivity {
private GameView myGameView;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        myGameView = new GameView(this);
        setContentView(myGameView);
    }

    @Override
    protected void onPause() {
        super.onPause();
        // The following call pauses the rendering thread.
        // If your OpenGL application is memory intensive,
        // you should consider de-allocating objects that
        // consume significant memory here.
        myGameView.onPause();
    }

    @Override
    protected void onResume() {
        super.onResume();
        // The following call resumes a paused rendering thread.
        // If you de-allocated graphic objects for onPause()
        // this is a good place to re-allocate them.
        myGameView.onResume();
    }
}
```

`GameView` 是 `GameView` 类的实例化，你现在需要创建它。在 Android Studio 的项目视图中右键单击包名。通常，您的包名类似于 `com.yourname.yourprojectname`。目前，您应该只看到您的包下面列出的 `MainActivity`。右键单击后，选择 New ![image](img/arrow.jpg) Java Class。将新类命名为 `GameView`。

`GameView` 类应该扩展 `GLSurfaceView`，如下所示:
```java
public class GameView extends GLSurfaceView {

    private final GameRenderer gameRenderer;

    public GameView(Context context) {
        super(context);

        setEGLContextClientVersion(2);

        gameRenderer = new GameRenderer(context);

        setRenderer(gameRenderer);

    }
}
```

需要注意的是 `GameRenderer` 是你需要创建的另一个类(很快)。它实现了一个作为游戏循环的 OpenGL ES 渲染器。使用 `GLSurfaceViewer` 查看 OpenGL ES 渲染器，这是 `GameView` 类的目的。

行 `setEGLContextClientVersion(2)` 将 OpenGL ES 的版本设置为版本 2。

让我们创建渲染器。再次，在 Android Studio 的项目窗口中右键单击您的包，并选择 New ![image](img/arrow.jpg) Java Class。将这个类命名为 `GameRenderer`。

`GameRenderer` 应该实现 `GLSurfaceView.Renderer`，设置如下:

```java
public class GameRenderer implements GLSurfaceView.Renderer {

    private static final String TAG = "GameRenderer";
    private Context context;
    public static float[] mMVPMatrix = new float[16];
    public static float[] mProjectionMatrix = new float[16];
    public static float[] mViewMatrix = new float[16];

    private Starfield starfield;

    public GameRenderer(Context gameContext) {
        context = gameContext;
    }

    @Override
    public void onSurfaceCreated(GL10 unused, EGLConfig config) {
        GLES20.glClearColor(0.0f, 0.0f, 0.0f, 1.0f);

        starfield = new Starfield();

    }

    @Override
    public void onSurfaceChanged(GL10 unused, int width, int height) {
        GLES20.glViewport(0, 0, width, height);

        float ratio = (float) width / height;

        Matrix.frustumM(mProjectionMatrix, 0, -ratio, ratio, -1, 1, 3, 7);

    }

    @Override
    public void onDrawFrame(GL10 unused) {
        float[] matrix = new float[16];

        GLES20.glClear(GLES20.GL_COLOR_BUFFER_BIT | GLES20.GL_DEPTH_BUFFER_BIT);

        Matrix.setLookAtM(mViewMatrix, 0, 0, 0, -3, 0f, 0f, 0f, 0f, 1.0f, 0.0f);

        Matrix.multiplyMM(mMVPMatrix, 0, mProjectionMatrix, 0, mViewMatrix, 0);

        starfield.draw(mMVPMatrix);

    }

    public static int loadShader(int type, String shaderCode){

        int shader = GLES20.glCreateShader(type);

        GLES20.glShaderSource(shader, shaderCode);
        GLES20.glCompileShader(shader);

        return shader;
    }

    public static void checkGlError(String glOperation) {
        int error;
        while ((error = GLES20.glGetError()) != GLES20.GL_NO_ERROR) {
            Log.e(TAG, glOperation + ": glError " + error);
            throw new RuntimeException(glOperation + ": glError " + error);
        }
    }

}
```

马上您可以看到这个类实例化了一个`Starfield`类，这是第四个也是最后一个需要设置的类。然而，在设置这个类之前，在游戏玩家中还有很多事情要做。

这个`onDrawFrame()`就是你的游戏循环。OpenGL 在一个循环中调用`onDrawFrame()`，因此它可以作为所有矩阵转换的中心区域。这是在屏幕上创建、移动、销毁和测试碰撞的地方。

此时，`onDrawFrame()`使用`glClear()`调用清空屏幕，并使用`matrix.setlookatm(mview matrix，0，0，0，-3，0f，0f，0f，0f，0f，1.0f，0.0f)`和`matrix.multiplymm(mMVPMatrix，0，mProjectionMatrix，0，mViewMatrix，0)`。

在你的包中添加一个新类，并将其命名为`Starfield`。该类应该按如下方式设置:

```java
public class Starfield {

    static float squareCoords[] = {
            -1f,  1f, 0.0f,   // top left
            -1f, -1f, 0.0f,   // bottom left
            1f, -1f, 0.0f,    // bottom right
            1f,  1f, 0.0f };  // top right

    private final short drawOrder[] = { 0, 1, 2, 0, 2, 3 };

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
            " gl_FragColor = texture2D(TexCoordIn, vec2(TexCoordOut.x ,TexCoordOut.y));" +
            "}";
    private float texture[] = {
            -1f, 1f,
            -1f, -1f,
            1f, -1f,
            1f, 1f,
    };

    private final FloatBuffer vertexBuffer;
    private final ShortBuffer drawListBuffer;
    private final int mProgram;
    private int mPositionHandle;
    private int mColorHandle;
    private int mMVPMatrixHandle;

    static final int COORDS_PER_VERTEX = 3;
    private final int vertexStride = COORDS_PER_VERTEX * 4;

    public Starfield() {
        ByteBuffer bb = ByteBuffer.allocateDirect(squareCoords.length * 4);
        bb.order(ByteOrder.nativeOrder());
        vertexBuffer = bb.asFloatBuffer();
        vertexBuffer.put(squareCoords);
        vertexBuffer.position(0);

        ByteBuffer dlb = ByteBuffer.allocateDirect(drawOrder.length * 2);
        dlb.order(ByteOrder.nativeOrder());
        drawListBuffer = dlb.asShortBuffer();
        drawListBuffer.put(drawOrder);
        drawListBuffer.position(0);

        int vertexShader = GameRenderer.loadShader(GLES20.GL_VERTEX_SHADER, vertexShaderCode);
        int fragmentShader = GameRenderer.loadShader(GLES20.GL_FRAGMENT_SHADER, fragmentShaderCode);

        mProgram = GLES20.glCreateProgram();
        GLES20.glAttachShader(mProgram, vertexShader);
        GLES20.glAttachShader(mProgram, fragmentShader);
        GLES20.glLinkProgram(mProgram);
    }

    public void draw(float[] mvpMatrix, float scroll) {

        GLES20.glUseProgram(mProgram);

        mPositionHandle = GLES20.glGetAttribLocation(mProgram, "vPosition");

        GLES20.glEnableVertexAttribArray(mPositionHandle);

        GLES20.glVertexAttribPointer(mPositionHandle, COORDS_PER_VERTEX,
                GLES20.GL_FLOAT, false,
                vertexStride, vertexBuffer);

        mMVPMatrixHandle = GLES20.glGetUniformLocation(mProgram, "uMVPMatrix");
        GameRenderer.checkGlError("glGetUniformLocation");
        GLES20.glUniformMatrix4fv(mMVPMatrixHandle, 1, false, mvpMatrix, 0);
        GameRenderer.checkGlError("glUniformMatrix4fv");
        GLES20.glDrawElements(GLES20.GL_TRIANGLES, drawOrder.length, GLES20.GL_UNSIGNED_SHORT, drawListBuffer);

        GLES20.glDisableVertexAttribArray(mPositionHandle);
    }

}
```

`Starfield` 类创建一个占据整个屏幕的正方形。然而，现在这个广场只是一个空的框架。在下一章中，你将把一幅图像映射到这个正方形中，并创建一个滚动的星域。