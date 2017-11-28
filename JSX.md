# Using JSX with domvm

While it is not possible to get 100% of domvm's features with JSX, you can get a lot done with `defineElementSpread` as your JSX pragma:

https://codepen.io/foxdonut/pen/KyBzmy?editors=0010

Furthermore, you can also define components with a bit of customization on the JSX pragma:

https://jsfiddle.net/kqurpfqk/

JSX offers the lowest common denominator, but there are numerous other factories in domvm that provide many things JSX cannot do. Another issue is that svg has its own factory in domvm, whereas JSX does not and would need help to disambiguate that during transpilation.

Still, it's nice to know that you can get a great deal of domvm's features with JSX and can work nicely say in an application where you don't need svg.
