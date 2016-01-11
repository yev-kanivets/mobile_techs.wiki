This is an Android application project to show the **[Feature branch workflow](https://ru.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)** in the action.

Application consists of two screens:
 * List of short weather forecasts for nearest days.
 * Detail weather forecast for selected day.

**[Open Weather Map API](http://openweathermap.org/api)** will be used to fetch data. APPID=b70089e1af8a0ebd6de44e16ff0da259

Tools and libraries:
 * [ButterKnife](http://jakewharton.github.io/butterknife/) for view injection.
 * [Retrofit](http://square.github.io/retrofit/) for REST requests.
 * [Recycler View](http://developer.android.com/intl/ru/reference/android/support/v7/widget/RecyclerView.html) is modern way to represent data collection.
 * [SQLite](http://startandroid.ru/ru/uroki/vse-uroki-spiskom/74-urok-34-hranenie-dannyh-sqlite) - native DB for Android.
 * [JUnit 4](http://junit.org/) for module testing.

For more details see [this Android Development course](https://www.udacity.com/course/developing-android-apps--ud853).