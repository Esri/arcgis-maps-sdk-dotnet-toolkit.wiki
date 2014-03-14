The simplest way to use it is by setting the IdentityManager ChallengeMethod to the static DoSignIn:
```code
   IdentityManager.Current.ChallengeMethod = SignInDialog.DoSignIn;
```

Note: The SignInDialog control is only available in Windows Desktop. Windows Store uses the built-in authentication dialogs instead. For Windows Phone you're currently required to provide and display a sign in UI when the challenge method delegate gets called.
