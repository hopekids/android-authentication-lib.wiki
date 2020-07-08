<h1 dir="rtl" align="right">
راهنمای SDK لاگین
</h1>

<p dir="rtl" align="right">
این راهنما در هفت گام حداقل کارهای لازم برای پیاده‌سازی و راه‌اندازی SDK لاگین در بازی شما را توضیح می‌دهد.
پیاده‌سازی این بخش به کمک کلاس‌های کمکی انجام شده است که در پوشهٔ util مربوط به پروژهٔ مثال android-authentication-lib قرار دارند. این کلاس‌ها کار شما را برای راه‌اندازی سریع SDK، مدیریت درخواست‌ها از thread اصلی برنامه‌ و… راحت‌تر می‌کنند.
</p>

<h2 dir="rtl" align="right">
یک: برنامه‌ای ساده برای لاگین
</h2>

<p dir="rtl" align="right">
خوب است که همیشه با مثالی شروع کنیم و با بازی با اجزای آن کار را جلو ببریم. سعی شده با ارائه مثال مناسب، پروسه پیاده سازی SDK به ساده ترین شکل باشد. برای دسترسی به فایل های مورد نیاز میتوانید از
<a href="https://github.com/hopekids/android-authentication-lib">این لینک</a> استفاده کنید.
</p>

<h2 dir="rtl" align="right">
دو: کتابخانه
</h2>

<p dir="rtl" align="right">
فایل IHopeKidsLoginService.aidl و پوشهٔ util از کد مثال را به پروژهٔ خود اضافه کنید. حواستان باشد که نام بستهٔ فایل‌های درون پوشهٔ util را با توجه به محل جدیدشان چنانچه لازم است ویرایش و به‌روز کنید. در انتهای این کار ساختار پوشه‌بندی پروژهٔ شما در android studio باید شبیه تصویر زیر باشد. 
</p>

![project structure](https://github.com/hopekids/android-authentication-lib/blob/master/screenshots/Util.png)

<h2 dir="rtl" align="right">
سه: مجوز دسترسی
</h2>

<p dir="rtl" align="right">
این کد را به فایل AndroidManifest.xml بازی خود اضافه کنید:
</p>

`<uses-permission android:name="ir.sadad.bami.sdk.LOGIN" />`

<h2 dir="rtl" align="right">
چهار: متغیرها
</h2>

<p dir="rtl" align="right">
پیش از صدا زدن متد onCreate مربوط به activity ای که لاگین را انجام می‌دهد، متغیرهای زیر را تعریف کنید و مقادیر پیش‌فرض مناسبی برای آن‌ها تعیین کنید:
</p>


```java    
    // Debug tag, for logging
    private static final String TAG = "";
        
    // (arbitrary) request code for the login flow
    private static final int RC_REQUEST = ;
    
    // The helper object
    private LoginHelper mLoginHelper;
```

<h2 dir="rtl" align="right">
پنج: onCreate
</h2>

<p dir="rtl" align="right">
به متد onCreate مربوط به activity ای که لاگین را انجام می‌دهد، کدهای زیر را اضافه کنید:
</p>

```java

mLoginHelper = new LoginHelper(this);

Log.d(TAG, "Starting setup.");
mLoginHelper.startSetup(new LoginHelper.OnLoginSetupListener() {
    @Override
    public void onLoginSetupFinished(LoginResult result) {
        if (!result.isSuccess()) {
            // Oh noes, there was a problem.
            Log.d(TAG, "Setup failed = " + result.getMessage());
        }
        // Hooray, login SDK is fully set up!
    }
});		
```

<h2 dir="rtl" align="right">
شش: کد های مربوط به پروسه لاگین
</h2>

<p dir="rtl" align="right">
برای اجرای پروسه ی لاگین، کافیست متد authenticate موجود در کلاس LoginHelper فراخوانی شود تا عملیات لاگین آغاز شود و درصورتی که کاربر قبل تر در برنامه هپ لاگین کرده باشد، اطلاعات مربوط به او بازگردانده میشود و در غیر این صورت، یک دیالوگ برای ورود شماره موبایل باز میشود.
</p>

```java
mLoginHelper.authenticate(MainActivity.this, RC_REQUEST, new LoginHelper.OnLoginFinishedListener() {
    @Override
    public void onLoginFinished(LoginResult loginResult, BProfile user) {
        Log.d(TAG, "onLoginFinished() called with: loginResult = [" + loginResult + "], user = [" + user + "]");

        switch (loginResult.getResponse()) {
            case LoginHelper.LOGIN_RESPONSE_USER_LOGGED_IN_BEFORE:
                Log.d(TAG, "User is already available: " + user.toString());
                break;
            case LoginHelper.LOGIN_RESPONSE_RESULT_OK:
                Log.d(TAG, "Authentication completed successfully: " + user.toString());
                break;
            default:
                Log.d(TAG, "Failed to authenticate: " + loginResult.getMessage());
                break;
        }
    }
});

@Override
protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    Log.d(TAG, "onActivityResult(): requestCode = [" + requestCode + "], resultCode = [" + resultCode + "], data = [" + data + "]");

    if (mLoginHelper == null) return;

    // Pass on the activity result to the helper for handling
    if (!mLoginHelper.handleActivityResult(requestCode, resultCode, data)) {
        // not handled, so handle it ourselves (here's where you'd
        // perform any handling of activity results not related to login sdk
        super.onActivityResult(requestCode, resultCode, data);
    } else {
        Log.d(TAG, "onActivityResult handled by LoginHelper.");
    }

}

```

<h2 dir="rtl" align="right">
هفت: onDestroy
</h2>

<p dir="rtl" align="right">
در زمان اتمام عمر activity، اتصال خود را از سرویس قطع کنید:
</p>

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    // very important:

    if (mLoginHelper != null) {
        mLoginHelper.dispose();
        mLoginHelper = null;
    }
}
```

<p dir="rtl" align="right">
پایان
</p>









