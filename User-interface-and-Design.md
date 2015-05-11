UI/UX updates and info are posted here. <br><br>
Color scheme. The apps use 7 primary colors in the ui, named as follows: <br>
1. accent_color <br>
2. primary_text <br>
3. secondary_text <br>
4. divider_color <br>
5. primary_color <br>
6. dark_primary <br>
7. light_primary <br><br>

Below is the sample UIColor category for iOS: <br>

    + (UIColor*) accent_color
    {
        return [UIColor colorWithRed:0.0/255.0 green:150.0/255.0 blue:136.0/255.0 alpha:1];
    }
    + (UIColor*) primary_text
    {
        return [UIColor colorWithRed:33.0/255.0 green:33.0/255.0 blue:33.0/255.0 alpha:1];
    }
    + (UIColor*) secondary_text
    {
        return [UIColor colorWithRed:114.0/255.0 green:114.0/255.0 blue:114.0/255.0 alpha:1];
    }
    + (UIColor*) divider_color
    {
        return [UIColor colorWithRed:182.0/255.0 green:182.0/255.0 blue:182.0/255.0 alpha:1];
    }
    + (UIColor*) primary_color
    {
        return [UIColor colorWithRed:158.0/255.0 green:158.0/255.0 blue:158.0/255.0 alpha:1];
    }
    + (UIColor*) dark_primary
    {
        return [UIColor colorWithRed:97.0/255.0 green:97.0/255.0 blue:97.0/255.0 alpha:1];
    }
    + (UIColor*) light_primary
    {
        return [UIColor colorWithRed:245.0/255.0 green:245.0/255.0 blue:245.0/255.0 alpha:1];
    }
    + (UIColor*) dark_accent
    {
        return [UIColor colorWithRed:0.0/255.0 green:121.0/255.0 blue:107.0/255.0 alpha:1];
    }
    + (UIColor*) light_accent
    {
        return [UIColor colorWithRed:178.0/255.0 green:223.0/255.0 blue:219.0/255.0 alpha:1];
    }
