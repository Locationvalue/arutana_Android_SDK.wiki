# はじめに

開発環境として Android Studio を利用し、インストール後の各種設定は準備されていることを前提にした手順となります。

# 導入手順

## 1.SDK をインストールする

[SDKインストール手順](SDKインストール手順_Android)を参考に、プロジェクトにSDKを追加してください。

## 2. 広告表示を実装する

### Java

```
package io.dearone.arutana.sample.video;

import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.content.Intent;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

import io.dearone.arutana.ArutanaErrorCode;
import io.dearone.arutana.video.ArutanaMovieAd;
import io.dearone.arutana.sample.video.databinding.ActivityMainBinding;
import io.dearone.arutana.video.ArutanaMovieListener;

public class MainActivity extends AppCompatActivity implements ArutanaMovieListener {
    private ActivityMainBinding binding;
    private ArutanaMovieAd movieAd;

    private static final String LOGTAG = "MainActivity";

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        this.binding = ActivityMainBinding.inflate(getLayoutInflater());
        View view = this.binding.getRoot();
        this.setContentView(view);

        this.movieAd = new ArutanaMovieAd(this);
        this.movieAd.setLocationId("6"); // 管理画面から払い出された広告枠ID
        this.movieAd.setUserId("1"); // ユーザーID
        this.movieAd.setEnableTestMode(true); // テストモードを有効化
        this.movieAd.setAdListener(this); // リスナーを設定
        this.movieAd.preload(); // 動画広告の読み込みを開始
    }

    @Override
    protected void onStop() {
        this.movieAd.dismiss(); // アクティビティの停止時は広告を削除します。
        super.onStop();
    }

    @Override
    public void arutanaMovieNonad() {
        Log.d(MainActivity.LOGTAG, "表示する広告がない場合に呼ばれます。");
    }

    @Override
    public void arutanaMovieReceiveAd() {
        Log.d(MainActivity.LOGTAG, "表示する広告の準備が完了した場合に呼ばれます。");
        this.movieAd.show(); // 広告を表示します。
    }

    @Override
    public void arutanaMovieShowAd() {
        Log.d(MainActivity.LOGTAG, "動画広告の表示が開始した際に呼ばれます。");
    }

    @Override
    public void arutanaMovieDidTapAd() {
        Log.d(MainActivity.LOGTAG, "動画広告がタップされ遷移先URLに遷移した際に呼ばれます。");
    }

    @Override
    public void arutanaMovieClose() {
        Log.d(MainActivity.LOGTAG, "動画広告が閉じられた場合に呼ばれます。");
    }

    @Override
    public void arutanaMovieStartFull() {
        Log.d(MainActivity.LOGTAG, "動画広告の全画面表示が開始した際に呼ばれます。");
    }

    @Override
    public void arutanaMovieEndFull() {
        Log.d(MainActivity.LOGTAG, "動画広告の全画面表示が終了した際に呼ばれます。");
    }

    @Override
    public void arutanaMovieFailedToReceiveAd(ArutanaErrorCode arutanaErrorCode) {
        Log.d(MainActivity.LOGTAG, "表示する広告の取得ができなかった場合に呼ばれます。");
        switch (arutanaErrorCode) {
            case EXCEED_LIMIT:      // エラー多発
            case NEED_CONNECTION:   // ネットワーク不通
            case NO_AD:             // 広告レスポンスなし
            default:
                break;
        }
    }
}
```
