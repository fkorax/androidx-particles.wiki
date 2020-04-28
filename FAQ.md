# Frequently Asked Questions

### My particles are always shown in the top left corner, what is going on?

It is due to how Android works.

For the particle system to function correctly, the View it's anchored to must already be measured when it is created by `ParticleSystem.emit()` or `ParticleSystem.oneShot()`.
Inside `onCreate()` or `onStart()`, the Views are not yet measured, meaning that while instances of `ParticleSystem` can be created by those methods, calling `emit()` or `oneShot()` from inside them will cause the particle system to always appear in the top left corner.  
To fix this issue, a `ViewTreeObserver` can be used to observe when the layout has been measured.

This is a standard issue on Android, for further information check out [this question](http://stackoverflow.com/questions/3779173/determining-the-size-of-an-android-view-at-runtime) on Stack Overflow or [Leonids issue #22](https://github.com/plattysoft/Leonids/issues/22).