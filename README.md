![Pixel Collector — a pixel-art observatory above a violet city](./observatory.svg)

# How many pixels does it take to recognize a heart?

I’m an engineering student curious about how machines learn patterns and how people keep systems safe. I like questions I can turn into small experiments. Here’s one you can try without leaving this page.

```text
   01 / ORIGINAL       02 / NOISY         03 / MISSING

     .##.##.             .##.##.             .##.##.
     #######             ###.###             ##...##
     #######             #######             ##...##
     .#####.             .#####.             .#...#.
     ..###..             ..###..             ..###..
     ...#...             ...#...             ...#...
```

<details>
<summary><b>Which one would a simple image classifier pick?</b></summary>

Suppose a classifier gives one point for each pixel that matches the original, including the background. The noisy heart scores **41/42**. The hollow one scores **33/42**.

Now shift the original one column to the right, filling the left edge with dots and dropping the right edge. It scores **30/42**. A tiny movement cost more points than cutting out the center.

That’s the part of machine learning I find interesting. What did the model actually learn to recognize?

</details>

## Questions on my desk

| Field | Experiment I’d like to try |
| --- | --- |
| **AI & data science** | Can a classifier recognize the same shape at different sizes? |
| **Networking & Linux** | Which steps take the longest when my browser loads a page? |
| **Cybersecurity** | Can I spot a change in a sample log without flooding the screen with false alarms? |

*My favorite way to learn is to change one thing, predict the result, then find out where I was wrong.*
