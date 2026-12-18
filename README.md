# cl-boozer

**Boozer by ksaj** figures out what you're paying per mL of pure alcohol, once you've taken the empties back.

It started out as a Common Lisp script. There's now a [standalone Android app](#boozer-for-android) for those occasions when you're standing in the beer aisle and haven't thought to bring a Lisp interpreter.

## Why?

My friends and I were sitting around half corked after the Raptors soundly kicked some Warriors butt, and got to wondering what was the cheapest booze we had. Turns out, simply guessing is harder than you'd expect. Is it cheaper to get drunk on a 750 mL bottle of whisky or a fridge full of tall boys of strong Polish beer? How about that enticing bottle of fine Ontario cab-sauv?

In the spirit of competition, this is how I decided to find out.

## Boozer for Android

In the original README I said I'd like to add an ABV/ABW conversion, but first I'd have to come up with a better interface so it wouldn't start to feel like a game of 20 questions.

Six years later, I've got it down to one. How much is that stuff in the next aisle?

### Installation

Boozer 1.5 runs on Android 8.0 or newer. It works offline and doesn't require a Lisp interpreter or an account.

1. Download [Boozer-1.5.apk](Boozer-1.5.apk) to your phone.
2. Open **Files** or **My Files**, go to **Downloads** and tap the APK.
3. If Android asks, allow your file manager to install apps from this source. Tap **Install**, or **Update** if you already have Boozer installed.
4. Look for the neon martini glass with **ksaj** underneath it in your app drawer. Press and hold the icon to drag it onto your Home screen.

You can delete the downloaded APK once Boozer is installed.

### What do I put in?

| Field | What to enter |
| --- | --- |
| Size per container | The volume of **one** bottle or can. Tap a common size or type your own in mL. |
| Alcohol | The percentage on the label. Select **ABV** (alcohol by volume) or **ABW** (alcohol by weight). Swipe the dial, tap − or + for 0.1% steps, or type it in. |
| Containers | The number you're buying at that price. Leave it at 1 for a single. |
| Total paid | The price of the **whole purchase**, including refundable deposits. |
| Deposit each | What you get back for **one** empty, in cents. Enter 0 if there's no refund. |
| Drink name | Optional, although it helps if you're comparing half a dozen nearly identical cans. |

If the label says ABW, Boozer estimates the equivalent ABV automatically. For the curious, it divides ABW by 0.789, assuming the drink weighs about 1 gram per mL.

As before, a “bottle” can be a can, a Tetra Pak, a bar glass, a pitcher, etc. I've had very little luck getting a deposit back on a bar glass.

### Just looking?

The price per mL updates as you go. Tap **View result** for the breakdown, including the net cost and how much pure alcohol you're getting. Nothing gets saved unless you tap **Add to comparison**.

### Still looking?

Tap **Add to comparison**, then **Add another drink**. Boozer ranks the drinks from cheapest to most expensive per mL of pure alcohol and tells you how much less the cheapest costs than the runner-up.

You can look at the results, wander off down another aisle and add a third drink. Or a fourth. Tap any drink to see its figures again, or tap **×** to remove it. Your list stays on your phone, so you can close Boozer and tap **Compare** when you come back.

## The original Common Lisp versions

All three use the same calculation and take the alcohol percentage by volume.

| File | How to run it |
| --- | --- |
| [boozer.lisp](boozer.lisp) | Run `sbcl --script boozer.lisp` or `clisp boozer.lisp` from the command line. |
| [boozer-ecl.lisp](boozer-ecl.lisp) | Load it in CL REPL for Android and tap the lambda symbol. |
| [boozer-lw.lisp](boozer-lw.lisp) | Load it in LispWorks for the graphical version using CAPI. |

For a multipack, the Lisp scripts take the price of **one** container. The Android app will do the division for you.

## And....?

Oh yea... turns out Canadian sherry (Aspera) was by far the cheapest swill we had, at a whopping 6 cents per mL of pure alcohol.

Here's the original run. These were the prices at the time. Your mileage, and quite possibly your bottle return, may vary.

```text
Enter bottle size in mL: 750
Enter price in dollars: 9.20
Enter abv: 20
Enter bottle return in cents: 20
That's $0.060 per mL of pure alcohol.
```

I figured a six-pack of No Name beer ought to be among the cheapest of the beers. Here's what I got for one bottle.

```text
Enter bottle size in mL: 341
Enter price in dollars: 1.74
Enter abv: 5
Enter bottle return in cents: 10
That's $0.096 per mL of pure alcohol.
```

In the Android app you can enter the whole six-pack at **$10.44**, select **6** containers and leave the deposit at **10¢ each**. Same answer.

Now here's a can of Tatra, one of my favourites.

```text
Enter bottle size in mL: 500
Enter price in dollars: 2.15
Enter abv: 5.5
Enter bottle return in cents: 10
That's $0.075 per mL of pure alcohol.
```

The Tatra cost me 41 cents more at the till. Per mL of pure alcohol, the imported Polish beer was **22.5% cheaper** than No Name.

So much for simply guessing.

## Licence

It's public domain. See [LICENSE](LICENSE) for the particulars. If you find Boozer at all useful, drink a toast for me.

**Please drink responsibly.**
