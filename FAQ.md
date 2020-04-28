# Frequently Asked Questions

### Why are my particles always shown in the top left corner?

It is due to how Android works.

For the particle system to work fine, the Views must be already measured when it is created by `emit()` or `oneShot()`.
Inside `onCreate()` or `onStart()`, the Views are not yet measured, just created.
A `ViewTreeObserver` can be used to observe when the layout has been measured.

This is a standard issue on Android, for further information check out [this question](http://stackoverflow.com/questions/3779173/determining-the-size-of-an-android-view-at-runtime) on Stack Overflow or [Leonids issue #22](https://github.com/plattysoft/Leonids/issues/22).