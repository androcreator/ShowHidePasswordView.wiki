Welcome to the ShowHidePasswordView wiki!
* This view can help you to create custom Edit text view for showing and hiding password.
* You can use **ShowHidePasswordView** java class as a reusable component in the app. And you can customize according to your requirement and its very easy to modify as well.

## Create XML file as below:
  <?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="com.showhideview.MainActivity">


    <com.showhidepasswordview.ShowHidePasswordView
        android:id="@+id/showHideView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingBottom="8dp"
        android:maxLength="10"
        app:showPassword="SHOW"
        app:hidePassword="HIDE"
        android:imeOptions="actionNext"
        tools:layout_editor_absoluteY="0dp"
        tools:layout_editor_absoluteX="8dp">
    </com.showhidepasswordview.ShowHidePasswordView>
</LinearLayout>

### In Activity you can Access as below:
ShowHidePasswordView showHidePasswordView  = (ShowHidePasswordView) findViewById(R.id.showHideView);




