Unlike how most people categorize their colors and recipes, this formula relies on the HSV color model; Hue, Saturation, Value. Sometimes also called HSB; Hue, Saturation, Brightness. Brightness and Value can be used interchangeably.

For each ingredient **i** has hue **Hᵢ**, saturation per unit **sᵢ**, darkening per unit **dᵢ**
**nᵢ** is how many of that ingredient you put in.
Three fixed numbers per ingredient and nothing else. Ingredient constants are listed on the Constants page.

### Step 1
For each ingredient you need to first find it's weight:
> wᵢ = sᵢ × nᵢ

Hold on to the resulting number, as it will be needed again to calculate the Value.


### Step 2
Each ingredient becomes an arrow of length pointing at it's own hue:
> x = Σ wᵢ · cos(Hᵢ)

> y = Σ wᵢ · sin(Hᵢ)

Add the resulting arrows for each ingredient.

### Step 3
The direction the combined arrow points:
> H = atan2(y, x) → degrees, add 360 if negative

Darkening will never touch this.

The resulting degree is your Hue.

### Step 4
The length of the combined arrow, capped at 100:
> S = min(100, √(x² + y²))

The resulting number is your Saturation. 


### Step 5
The value:
> V = base − (Σ wᵢ − √(x² + y²)) − Σ dᵢnᵢ

> clamped to 0–100

> base = 100, or 99 when Σ wᵢ = 0

Starting at 100, subtract what cancelled out; everything you added in Step 1 minus what survived in Step 4. Then subtract every ingredient's inherit darkening, if any.

If nothing in the recipe provides a hue, the base value starts at 99, which is why pure greys land one step darker than the arithmetic suggest.

The resulting number is your Value.

### Step 6
Arrange what the numbers you came out to on the HSV model. Step 3 produced your Hue (H), Step 4 produced your Saturation (S), and Step 5 produced your Value (V). You can then plug that in to a color picker of choice (you can google Color Picker and use Google's native tool!) to get the resulting hex code.