package io.dearone.arutana;

public interface ArutanaListener {
    void onReceiveAd();
    void onFailedToReceiveAd(ArutanaErrorCode code);
    void onClickAd();
}
