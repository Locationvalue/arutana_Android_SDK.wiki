# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

# 導入手順

## 1.SDK をインストールする

[SDKインストール手順](SDKインストール手順_Android)を参考に、プロジェクトにSDKを追加してください。

# 2. 広告表示を実装する

## Java

```
import io.dearone.arutana.interstitial.ArutanaInterstitial;
import io.dearone.arutana.interstitial.ArutanaInterstitialListener;
import io.dearone.arutana.sample.interstitial.databinding.ActivityMainBinding;

public class MainActivity extends AppCompatActivity implements ArutanaInterstitialListener {
    private static final String LOGTAG = "MainActivity";

    private ActivityMainBinding binding;
    private ArutanaInterstitial arutanaInterstitial = null;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        this.binding = ActivityMainBinding.inflate(getLayoutInflater());
        View view = this.binding.getRoot();
        this.setContentView(view);

        this.arutanaInterstitial = new ArutanaInterstitial(this);
        this.arutanaInterstitial.setLocationId("広告枠ID"); // 管理画面から払い出された広告枠ID
        this.arutanaInterstitial.setUserId("ユーザーID"); // ユーザーID
        this.arutanaInterstitial.setEnableTestMode(true); // テストモードを有効化
        arutanaInterstitial.preload(); // 広告を事前に読み込みます。
    }

    @Override
    protected void onStop() {
        this.arutanaInterstitial.dismiss(); // アクティビティの停止時は広告を削除します。
        super.onStop();
    }

    // SDKからのコールバックを受け取るため、ArutanaInterstitialListenerを実装します。

    @Override
    public void onCloseInterstitial() {
        Log.d(MainActivity.LOGTAG, "モーダル広告が閉じられた際に呼ばれます");
    }

    @Override
    public void onReceiveAd() {
        Log.d(MainActivity.LOGTAG, "表示する広告の準備が完了した場合に呼ばれます。");
        arutanaInterstitial.showAsync(); // 広告を表示します。
    }

    @Override
    public void onFailedToReceiveAd(ArutanaErrorCode arutanaErrorCode) {
        Log.d(MainActivity.LOGTAG, "表示する広告の取得ができなかった場合に呼ばれます。");
        switch (arutanaErrorCode) {
            case EXCEED_LIMIT:      // エラー多発
            case NEED_CONNECTION:   // ネットワーク不通
            case NO_AD:             // 広告レスポンスなし
            default:
                break;
        }
    }

    @Override
    public void onClickAd() {
        Log.d(MainActivity.LOGTAG, "広告がクリックされた場合に呼ばれます");
    }
}

```

