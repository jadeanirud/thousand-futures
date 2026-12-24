# thousand-futures
Stress-testing a Monte Carlo stock model against reality: why it missed a 60% crash, and what happened when I tested it on ten stocks.


## What I found

I tested ten stocks over eleven years, 95 tests in total. I thought taking the past growth out would fix the model, and I was dead wrong. It didn't help at all: 83% landed inside the range, against 85% with the growth left in.

Here's what I actually found. The model says it's 90% sure where a stock will land. For giants like Reliance and TCS, it was right 93% of the time. For the wild ones, only 78%. My best guess is that it thinks a stock will stay as jumpy as it's always been, and the wild ones don't.

So it works best on the stocks you're least worried about. It's a strong hint, not proof, because 95 tests isn't a lot and stocks tend to crash together.

Try it here: https://jadeanirud.github.io/thousand-futures/
