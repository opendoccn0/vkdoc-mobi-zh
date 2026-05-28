# 三十六、基本服务模式

既然您已经看到了组成服务及其客户端的各个部分，那么让我们来研究几个使用服务的场景以及如何实现这些场景。

### 下载器

如果您选择从 Android Market 下载一些东西，在下载开始后，您可以自由地完全退出 Market 应用。这并不会取消下载——尽管屏幕上没有显示任何 Android Market 活动，下载和安装仍会运行至完成。

在您的应用中可能会有类似的场景。也许您希望用户能够下载购买的电子书、下载游戏地图、从“投件箱”文件共享服务下载文件，或者下载其他类型的资料，并且您希望允许他们在后台下载时退出应用。

Android 2.3 引入了`DownloadManager`（包含在第三十四章中），它可以为你处理那个功能。然而，至少到 2011 年，你可能需要在旧版本的 Android 上使用这种功能。因此，本节将介绍一个下载器，您可以将它集成到您的应用中，以支持早期版本的 Android。本节评审的样本项目为`Services/Downloader`。

#### 设计

这种情况非常适合使用命令模式和`IntentService`。`IntentService`有一个后台线程，所以下载需要多长时间都可以。一个`IntentService`会在工作完成后自动关闭，所以服务不会停滞，你也不需要担心自己会关闭它。您的活动可以简单地通过`startService()`向`IntentService`发送一个命令，告诉它开始工作。

不可否认，当您想让活动知道下载何时完成时，事情变得有点棘手。这个例子将展示如何使用`Messenger`来达到这个目的。

#### 服务实现

下面是这个`IntentService`的实现，命名为`Downloader`:

```java
package com.commonsware.android.downloader;

import android.app.Activity;
import android.app.IntentService;
import android.content.Intent;
import android.os.Bundle;
import android.os.Environment;
import android.os.Message;
import android.os.Messenger;
import android.util.Log;
import java.io.File;
import java.io.FileOutputStream;
import java.io.IOException;
import org.apache.http.client.ResponseHandler;
import org.apache.http.client.HttpClient;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.BasicResponseHandler;
import org.apache.http.impl.client.DefaultHttpClient;

public class Downloader extends IntentService {
  public static final String
EXTRA_MESSENGER="com.commonsware.android.downloader.EXTRA_MESSENGER";
  private HttpClient client=null;

  public Downloader() {
    super("Downloader");
  }

  @Override
  public void onCreate() {
    super.onCreate();
    client=new DefaultHttpClient();
  }

  @Override
  public void onDestroy() {
    super.onDestroy();
    client.getConnectionManager().shutdown();
  }

  @Override
  public void onHandleIntent(Intent i) {
    HttpGet getMethod=new HttpGet(i.getData().toString());
    int result=Activity.RESULT_CANCELED;

    try {
      ResponseHandler<byte[]> responseHandler=new ByteArrayResponseHandler();
      byte[] responseBody=client.execute(getMethod, responseHandler);
      File output=new File(Environment.getExternalStorageDirectory(),
                           i.getData().getLastPathSegment());

      if (output.exists()) {
        output.delete();
      }

      FileOutputStream fos=new FileOutputStream(output.getPath());
      fos.write(responseBody);
      fos.close();
      result=Activity.RESULT_OK;
    }
    catch (IOException e2) {
      Log.e(getClass().getName(), "Exception in download", e2);
    }

    Bundle extras=i.getExtras();

    if (extras!=null) {
      Messenger messenger=(Messenger)extras.get(EXTRA_MESSENGER);
      Message msg=Message.obtain();
      msg.arg1=result;

      try {
        messenger.send(msg);
      }
      catch (android.os.RemoteException e1) {
        Log.w(getClass().getName(), "Exception sending message", e1);
      }
    }
  }
}
```

在`onCreate()`中，我们获得一个`DefaultHttpClient`对象，如第三十四章所述。在`onDestroy()`，我们关闭了客户端。这样，如果按顺序调用几个下载请求，我们可以使用单个`DefaultHttpClient`对象。只有在所有排队的工作完成后，`IntentService`才会关闭。

大部分工作在`onHandleIntent()`中完成，每次调用`startService()`时，在后台线程上的`IntentService`中调用。对于`Intent`，我们通过调用所提供的`Intent`上的`getData()`来获取要下载的文件的 URL。实际上下载文件使用了`DefaultHttpClient`对象和`HttpGet`对象。然而，由于文件可能是二进制的（例如 MP3）而不是文本，我们不能使用`BasicResponseHandler`。相反，我们使用一个`ByteArrayResponseHandler`，它是从`BasicResponseHandler`的源代码中克隆的自定义`ResponseHandler`，但是它返回一个`byte[]`而不是一个`String`:

```java
package com.commonsware.android.downloader;

import java.io.IOException;
import org.apache.http.HttpEntity;
import org.apache.http.HttpResponse;
import org.apache.http.StatusLine;
import org.apache.http.client.ResponseHandler;
import org.apache.http.client.HttpResponseException;
import org.apache.http.util.EntityUtils;
```

# ByteArrayResponseHandler 与 Android 服务

## ByteArrayResponseHandler

```java
public class ByteArrayResponseHandler implements ResponseHandler<byte[]> {

  public byte[] handleResponse(final HttpResponse response)
                  throws IOException, HttpResponseException {
    StatusLine statusLine=response.getStatusLine();

    if (statusLine.getStatusCode()>=300) {
      throw new HttpResponseException(statusLine.getStatusCode(),
                                       statusLine.getReasonPhrase());
    }

    HttpEntity entity=response.getEntity();
    if (entity==null) {
      return(null);
    }

    return(EntityUtils.toByteArray(entity));
  }
}
```

一旦文件被下载到外部存储器，我们需要提醒活动工作已经完成。如果活动对这类消息感兴趣，它会将一个`Messenger`对象作为`EXTRA_MESSENGER`附加到`Intent`上。`Downloader`获取`Messenger`，创建一个空的`Message`对象，并将结果代码放入`Message`的`arg1`字段。然后，它将`Message`发送给活动。如果活动在此之前被销毁，发送消息的请求将失败，并显示一个`RemoteObjectException`。

由于这是一个`IntentService`，如果没有更多工作等待完成，它将在`onHandleIntent()`完成时自动关闭。

## 使用服务

演示`Downloader`用法的活动有一个简单的 UI，由一个大按钮组成:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Button xmlns:android="http://schemas.android.com/apk/res/android"
  android:id="@+id/button"
  android:layout_width="fill_parent"
  android:layout_height="fill_parent"
  android:text="Do the Download"
  android:onClick="doTheDownload"
/>
```

该 UI 通常在`onCreate()`中初始化:

```java
@Override
public void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  setContentView(R.layout.main);
  b=(Button)findViewById(R.id.button);
}
```

当用户点击按钮时，调用`doTheDownload()`禁用按钮(防止意外重复下载)并调用`startService()`:

```java
public void doTheDownload(View v) {
  b.setEnabled(false);
  Intent i=new Intent(this, Downloader.class);
  i.setData(Uri.parse("http://commonsware.com/Android/excerpt.pdf"));
  i.putExtra(Downloader.EXTRA_MESSENGER, new Messenger(handler));
  startService(i);
}
```

在这里，我们忽略的`Intent`有要下载的文件的 URL(在这种情况下，是指向 PDF 的 URL)，外加额外的`EXTRA_MESSENGER`中的`Messenger`。该`Messenger`是通过活动的`Handler`的附件创建的:

```java
private Handler handler=new Handler() {
  @Override
  public void handleMessage(Message msg) {
    b.setEnabled(true);
    Toast
      .makeText(DownloaderDemo.this, "Download complete!",
                Toast.LENGTH_LONG)
      .show();
  }
};
```

如果下载完成时活动仍在，则`Handler`启用按钮并显示一个`Toast`让用户知道下载已完成。请注意，该活动忽略了服务提供的结果代码，尽管原则上它可以在成功和失败的情况下做一些不同的事情。

## 音乐播放器

Android 中的大多数音频播放器应用——音乐、有声读物或其他——都不需要用户留在播放器应用中来保持它的运行。相反，用户可以继续用他们的设备做其他事情，在背景中播放音频。这在许多方面与上一节中的下载场景相似。然而，在这种情况下，*用户*是控制工作(播放音频)何时结束的人。

本节评审的样本项目为`Services/FakePlayer`。

### 设计

我们将再次使用`startService()`，因为我们希望服务即使在启动它的活动被销毁后也能运行。然而，这一次我们将使用常规的而不是`IntentService`。一个`IntentService`被设计用来工作和停止自己，然而在这种情况下，我们希望用户能够停止音乐播放。

由于音乐播放超出了本书的范围，该服务将简单地剔除那些特定的操作。

### 服务实现

下面是这个`Service`的实现，命名为`PlayerService`:

```java
package com.commonsware.android.fakeplayer;

import android.app.Service;
import android.content.Intent;
import android.os.Bundle;
import android.os.IBinder;
import android.util.Log;

public class PlayerService extends Service {
  public static final String EXTRA_PLAYLIST="EXTRA_PLAYLIST";
  public static final String EXTRA_SHUFFLE="EXTRA_SHUFFLE";
  private boolean isPlaying=false;

  @Override
  public int onStartCommand(Intent intent, int flags, int startId) {
    String playlist=intent.getStringExtra(EXTRA_PLAYLIST);
    boolean useShuffle=intent.getBooleanExtra(EXTRA_SHUFFLE, false);
    play(playlist, useShuffle);       
    return(START_NOT_STICKY);
  }

  @Override
  public void onDestroy() {
    stop();
  }

  @Override
  public IBinder onBind(Intent intent) {
    return(null);
  }

  private void play(String playlist, boolean useShuffle) {
    if (!isPlaying) {
      Log.w(getClass().getName(), "Got to play()!");
      isPlaying=true;
    }
  }

  private void stop() {
    if (isPlaying) {
      Log.w(getClass().getName(), "Got to stop()!");
      isPlaying=false;
    }
  }
}
```

在这种情况下，我们真的不需要`onCreate()`的任何东西，所以我们跳过生命周期方法。另一方面，我们必须实现`onBind()`，因为那是`Service`子类的必需方法。`IntentService`为我们实现了`onBind()`，这就是为什么`Downloader`示例不需要它。

当客户端调用`startService()`时，在`PlayerService`中调用`onStartCommand()`。在这里，我们得到了`Intent`，并挑选出一些额外的东西来告诉我们回放什么(`EXTRA_PLAYLIST`)和其他配置细节(例如`EXTRA_SHUFFLE`)。`onStartCommand()`调用`play()`，它简单地标记我们的播放器正在播放，并向 LogCat 记录一条消息——一个真正的音乐播放器会使用`MediaPlayer`开始播放播放列表中的第一首歌曲。`onStartCommand()`返回`START_NOT_STICKY`，表示如果 Android 必须终止该服务(例如，由于内存不足)，则在条件改善后不应重启。

`onDestroy()`通过调用`stop()`方法停止播放音乐(理论上是这样的)。同样，这只是向 LogCat 记录一条消息，并更新我们内部的“我们正在玩”标志。

在讨论通知的第三十七章中，我们将再次讨论这个示例并讨论`startForeground()`的使用，它使用户更容易回到音乐播放器，并让 Android 知道该服务正在提供部分前台体验，因此不应被关闭。

### 使用服务

演示`PlayerService`用法的`FakePlayer`活动的 UI 比上一个示例中的 UI 更复杂，它由两个大按钮组成:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    >
  <Button
      android:layout_width="fill_parent"
      android:layout_height="fill_parent"
      android:layout_weight="1"
      android:text="Start the Player"
      android:onClick="startPlayer"
      />
  <Button
      android:layout_width="fill_parent"
      android:layout_height="fill_parent"
      android:layout_weight="1"
      android:text="Stop the Player"
      android:onClick="stopPlayer"
      />
</LinearLayout>
```

活动本身并不复杂:

```java
package com.commonsware.android.fakeplayer;

import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;

public class FakePlayer extends Activity {
  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
  }

  public void startPlayer(View v) {
    Intent i=new Intent(this, PlayerService.class);
    i.putExtra(PlayerService.EXTRA_PLAYLIST, "main");
    i.putExtra(PlayerService.EXTRA_SHUFFLE, true);
    startService(i);
  }

  public void stopPlayer(View v) {
    stopService(new Intent(this, PlayerService.class));
  }
}
```

`onCreate()`方法只是加载 UI。`startPlayer()`方法用假值为`EXTRA_PLAYLIST`和`EXTRA_SHUFFLE`构造一个`Intent`，然后调用`startService()`。单击顶部按钮后，您将在 LogCat 中看到相应的消息。类似地，`stopPlayer()`调用`stopService()`，触发第二个 LogCat 消息。值得注意的是，您不需要在这些按钮点击之间保持活动运行—您可以通过按 BACK 退出活动，稍后再回来停止服务。

### Web 服务接口

如果您打算使用 REST 风格的 web 服务，您可能希望为该服务创建一个 Java 客户端 API。这允许您隔离关于 web 服务的细节(URL、授权凭证等。)放在一个地方，使应用的其余部分只使用发布的 API。如果客户端 API 可能涉及状态，比如会话 ID 或缓存的结果，您可能希望使用服务来实现客户端 API。在这种情况下，最自然的服务形式是发布一个`Binder`，这样客户就可以调用一个“真正的”API，服务将它转换成 HTTP 请求。

在这种情况下，我们希望为国家气象局的预测 web 服务创建一个客户端 Java API，这样我们就可以获得给定纬度和经度(针对美国的地理位置)的天气预测(时间戳、预计温度和预计降雨量)。您可能还记得，我们在第三十四章中研究了这个 web 服务。

本节评审的样本项目为`Services/WeatherAPI`。

#### 设计

要使用绑定模式，我们需要从“binder”对象中公开一个 API。由于天气预报以一种非常糟糕的 XML 结构到达，我们将让绑定器负责解析 XML。因此，绑定器将有一个`getForecast()`方法来获取一个`Forecast`对象的`ArrayList`，每个`Forecast`代表一个时间戳/温度/降雨量三元组。

同样，为了提供要检索的预测名单的纬度和经度，我们将使用一个`Location`对象，它将从 GPS 获得。这部分样品将在第三十九章中更详细地描述。

因为 web 服务调用可能需要一段时间，所以在主应用线程上这样做是不安全的。在这个示例中，我们将让服务使用一个`AsyncTask`来调用我们的天气 API，因此活动很大程度上可以忽略线程问题。

#### 轮换挑战

第二十章指出了活动中涉及方向变更(或其他配置变更)和后台线程的问题。给出的解决方案是将`onRetainNonConfigurationInstance()`与静态内部类`AsyncTask`实现一起使用，并手动将其与新的配置更改后的活动相关联。

绑定模式也会出现同样的问题，这也是绑定难以使用的原因之一。如果我们从一个活动绑定到一个服务，在方向改变后，这个绑定不会神奇地传递到新的活动实例。相反，我们需要做两件事:

*   绑定到服务不是通过使用活动作为`Context`，而是通过使用`getApplicationContext()`，因为`Context`是一个将在我们的流程的生命周期中存在的服务

*   作为配置更改的一部分，将表示此绑定的`ServiceConnection`从旧的活动实例传递到新的活动实例

为了完成第二个壮举，我们将需要使用我们在第二十章中使用的相同的`onRetainNonConfigurationInstance()`技巧。

#### 服务实现

我们的服务端逻辑分为三个类，`Forecast`、`WeatherBinder`和`WeatherService`，外加一个接口，`WeatherListener`。

##### 天气预报

`Forecast`类仅仅封装了三段预测数据——时间戳、温度和指示预期降雨量的图标(如果有):

```java
package com.commonsware.android.weather;

class Forecast {
  String time="";
  Integer temp=null;
  String iconUrl="";

  String getTime() {
    return(time);
  }

  void setTime(String time) {
```

# 界面

因为我们将在服务的后台线程上获取实际的天气预报，所以我们有一个小小的 API 挑战——对我们的绑定器的调用是同步的。因此，我们不能有一个返回我们预测的`getForecast()`方法。相反，我们需要为服务提供一些方法来将预测返回给我们的活动。在这种情况下，我们将传入一个侦听器对象(`WeatherListener`)，服务将在预测就绪时使用该对象:

```java
package com.commonsware.android.weather;

import java.util.ArrayList;

public interface WeatherListener {
  void updateForecast(ArrayList<Forecast> forecast);
  void handleError(Exception e);
}
```

# 活页夹

`WeatherBinder`扩展了`Binder`，这是本地绑定模式的一个要求。除此之外，API 由我们决定。

因此，我们公开了三种方法:

*   `onCreate()`:当`WeatherBinder`被设置时被调用，这样我们可以得到一个`DefaultHttpClient`对象用于 web 服务
*   `onDestroy()`:当不再需要`WeatherBinder`时被调用，这样我们可以关闭那个`DefaultHttpClient`对象
*   `getForecast()`:我们的活动使用的主要公共 API，当给定一个`Location`时，启动后台工作来创建我们的`Forecast`对象的`ArrayList`

```java
package com.commonsware.android.weather;

import android.app.Service;
import android.content.Context;
import android.content.Intent;
import android.location.Location;
import android.os.AsyncTask;
import android.os.Binder;
import android.os.Bundle;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import org.apache.http.client.ResponseHandler;
import org.apache.http.client.HttpClient;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.BasicResponseHandler;
import org.apache.http.impl.client.DefaultHttpClient;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;

public class WeatherBinder extends Binder {
  private String forecast=null;
  private HttpClient client=null;
  private String format=null;

  void onCreate(Context ctxt) {
    client=new DefaultHttpClient();
    format=ctxt.getString(R.string.url);
  }

  void onDestroy() {
    client.getConnectionManager().shutdown();
  }

  void getForecast(Location loc, WeatherListener listener) {
    new FetchForecastTask(listener).execute(loc);
  }

  private ArrayList<Forecast> buildForecasts(String raw) throws Exception {
    ArrayList<Forecast> forecasts=new ArrayList<Forecast>();
    DocumentBuilder builder=DocumentBuilderFactory
                             .newInstance()
                             .newDocumentBuilder();
    Document doc=builder.parse(new InputSource(new StringReader(raw)));
    NodeList times=doc.getElementsByTagName("start-valid-time");
    for (int i=0;i<times.getLength();i++) {
      Element time=(Element)times.item(i);
      Forecast forecast=new Forecast();
      forecasts.add(forecast);
      forecast.setTime(time.getFirstChild().getNodeValue());
    }
    NodeList temps=doc.getElementsByTagName("value");
    for (int i=0;i<temps.getLength();i++) {
      Element temp=(Element)temps.item(i);
      Forecast forecast=forecasts.get(i);
      forecast.setTemp(new Integer(temp.getFirstChild().getNodeValue()));
    }
    NodeList icons=doc.getElementsByTagName("icon-link");
    for (int i=0;i<icons.getLength();i++) {
      Element icon=(Element)icons.item(i);
      Forecast forecast=forecasts.get(i);
      forecast.setIcon(icon.getFirstChild().getNodeValue());
    }
    return(forecasts);
  }

  class FetchForecastTask extends AsyncTask<Location, Void, ArrayList<Forecast>> {
    Exception e=null;
    WeatherListener listener=null;

    FetchForecastTask(WeatherListener listener) {
      this.listener=listener;
    }

    @Override
    protected ArrayList<Forecast> doInBackground(Location... locs) {
```

## 服务

`WeatherService`相当短，业务逻辑委托给`WeatherBinder`:

```java
package com.commonsware.android.weather;

import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import java.util.ArrayList;

public class WeatherService extends Service {
  private final WeatherBinder binder=new WeatherBinder();

  @Override
  public void onCreate() {
    super.onCreate();
    binder.onCreate(this);
  }

  @Override
  public IBinder onBind(Intent intent) {
    return(binder);
  }

  @Override
  public void onDestroy() {
    super.onDestroy();
    binder.onDestroy();
  }
}
```

我们的`onCreate()`和`onDestroy()`方法委托给了`WeatherBinder`，而`onBind()`返回了`WeatherBinder`本身。

### 使用服务

从表面上看，`WeatherDemo`活动应该很简单:

*   绑定到`onCreate()`中的服务
*   安排获取 GPS 定位，以`Location`对象的形式
*   当出现修正时，使用`WeatherBinder`获得预测，将其转换成 HTML，并显示在`WebView`中
*   解除与`onDestroy()`中服务的绑定

然而，我们决定使用绑定模式并让活动处理后台线程，这意味着需要做的工作比那些要点更多。

首先，这里是完整的`WeatherDemo`实现:

```java
package com.commonsware.android.weather;

import android.app.Activity;
import android.app.AlertDialog;
import android.content.ComponentName;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.content.ServiceConnection;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.os.AsyncTask;
import android.os.Bundle;
import android.os.DeadObjectException;
import android.os.RemoteException;
import android.os.IBinder;
import android.util.Log;
import android.webkit.WebView;
import java.util.ArrayList;

public class WeatherDemo extends Activity {
  private WebView browser;
  private LocationManager mgr=null;
  private State state=null;
  private boolean isConfigurationChanging=false;

  @Override
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    browser=(WebView)findViewById(R.id.webkit);
    state=(State)getLastNonConfigurationInstance();

    if (state==null) {
      state=new State();
      getApplicationContext()
        .bindService(new Intent(this, WeatherService.class),
                     state.svcConn, BIND_AUTO_CREATE);
    }
    else if (state.lastForecast!=null) {
      showForecast();
    }

    state.attach(this);
    mgr=(LocationManager)getSystemService(LOCATION_SERVICE);
    mgr.requestLocationUpdates(LocationManager.GPS_PROVIDER,
                               3600000, 1000, onLocationChange);
  }

  @Override
  public void onDestroy() {
    super.onDestroy();

    if (mgr!=null) {
      mgr.removeUpdates(onLocationChange);
    }

    if (!isConfigurationChanging) {
```

大部分代码仅仅是使用`DefaultHttpClient`和`HttpGet`对象执行 web 服务请求，并使用 DOM 解析器将 XML 转换成`Forecast`对象。然而，这被包装在一个`FetchForecastTask`中，一个`AsyncTask`，它将在后台线程上执行 HTTP 操作和解析。在`onPostExecute()`中，任务调用我们的`WeatherListener`，要么提供预测(`updateForecast()`)，要么移交一个被提出的`Exception`(`handleError()`)。

## 管理国家

我们需要确保我们的`ServiceConnection`可以在配置变更的活动实例之间传递。因此，我们有一个`State`静态内部类来保存它，加上另外两个信息：与状态相关联的`Activity`，以及一个显示我们检索到的上一次预测的`String`：

```java
static class State implements WeatherListener {
  WeatherBinder weather=null;
  WeatherDemo activity=null;
  String lastForecast=null;

  void attach(WeatherDemo activity) {
    this.activity=activity;
  }

  public void updateForecast(ArrayList<Forecast> forecast) {
    lastForecast=generatePage(forecast);
    activity.showForecast();
  }

  public void handleError(Exception e) {
    activity.goBlooey(e);
  }

  ServiceConnection svcConn=new ServiceConnection() {
    public void onServiceConnected(ComponentName className,
                                   IBinder rawBinder) {
      weather=(WeatherBinder)rawBinder;
    }

    public void onServiceDisconnected(ComponentName className) {
      weather=null;
    }
  };
}
```

现在，让我们看看服务连接和后台线程的亮点。

`lastForecastString`允许我们在配置更改后重新显示生成的 HTML。否则，当用户旋转屏幕时，我们将丢失我们的预测(仅保存在旧实例的`WebView`中)，并且将不得不检索一个新的或者等待 GPS 定位。

我们从`onRetainNonConfigurationInstance()`返回这个`State`对象:

```
@Override
public Object onRetainNonConfigurationInstance() {
  isConfigurationChanging=true;
  return(state);
}
```

在`onCreate()`中，如果没有非配置实例，我们创建一个新的`State`并绑定到服务，因为我们目前没有服务连接。另一方面，如果`onCreate()`从`getLastNonConfigurationInstance()`得到一个`State`，它简单地保持那个状态并在`WebView`重新加载我们的预测。在任一情况下，`onCreate()`向`State`表明新的活动实例是当前的活动实例:

```
@Override
public void onCreate(Bundle savedInstanceState) {
  super.onCreate(savedInstanceState);
  setContentView(R.layout.main);
  browser=(WebView)findViewById(R.id.webkit);
  state=(State)getLastNonConfigurationInstance();
  if (state==null) {
    state=new State();
    getApplicationContext()
      .bindService(new Intent(this, WeatherService.class),
                    state.svcConn, BIND_AUTO_CREATE);
  }
  else if (state.lastForecast!=null) {
    showForecast();
  }
  state.attach(this);
  mgr=(LocationManager)getSystemService(LOCATION_SERVICE);
  mgr.requestLocationUpdates(LocationManager.GPS_PROVIDER,
                             3600000, 1000, onLocationChange);
}
```

根据天气预报的主观重要性，您可能会认为您的应用及其服务不一定是设备上运行的最重要的东西。回想一下，前一章强调了`bindService()`的`BIND_ALLOW_OOM_MANAGEMENT`参数，这是 Android 4.0 的新参数。天气预报可能没有保持电话通话那么重要，所以我们可以选择修改前面的`onCreate()`方法中的`bindService()`调用，以便在内存不足的情况下自愿回收 OOM 内存(并销毁进程):

```
bindService(new Intent(this, WeatherService.class),
                    state.svcConn, BIND_AUTO_CREATE |
                    BIND_ALLOW_OOM_MANAGEMENT );
```

这并不影响我们其余的逻辑。

#### 是时候解开束缚了

当调用`onCreate()`时，如果服务没有通过`getLastNonConfigurationInstance()`接收到`State`(在这种情况下，我们已经被绑定了)，我们就绑定到服务。这就引出了一个问题:我们什么时候解除与服务的绑定？

我们希望在活动被销毁时解除绑定，但如果活动由于配置更改而被销毁，则不需要解除绑定。

不幸的是，从`onDestroy()`开始就没有内置的方法来做出决定。有一个`isFinishing()`方法，我们可以调用一个`Activity`，如果活动永久结束，它将返回`true`，否则返回`false`。对于配置更改，它会返回`false`,但如果活动被销毁以释放 RAM，并且用户可以通过 Back 按钮返回，它也会返回`false`。

这就是为什么`onRetainNonConfigurationInstance()`将`WeatherDemo`中的一个`isConfigurationChanging`标志翻转为`true`。那面旗最初是`false`。然后，我们检查该标志，看是否应该从服务中解除绑定:

```
@Override
public void onDestroy() {
  super.onDestroy();
  if (mgr!=null) {
    mgr.removeUpdates(onLocationChange);
  }
  if (!isConfigurationChanging) {
    getApplicationContext().unbindService(state.svcConn);
  }
}
```