Added `getDuration(path)`, `getIntList(path)`, and the rest of the numbers (double, float, long).


#### Working with java.time.Duration

* `getDuration(path)` get a duration
* `getDurationList(path)` get a duration list

Konf supports "10 seconds" style config for duration as well as
having built-in functions and support for ISO-8601. See documentation 
for [duration config](https://github.com/advantageous/konf/wiki/Working-with-Durations)
for more details.

##### 

Konf can reads list of numbers. 

* `getIntList` reads list of ints
* `getLongList` reads list of longs
* `getDoubleList` reads list of doubles
* `getFloatList` reads list of floats

See documentation [list of number configuration](https://github.com/advantageous/konf/wiki/Working-with-lists-of-ints,-longs,-doubles,) 
for more details.


#### Thanks

If you like our [configuration project](https://github.com/advantageous/konf), please try our 
[Reactive Java project](https://github.com/advantageous/reakt)
or our [Actor based microservices lib](https://github.com/advantageous/qbit).

