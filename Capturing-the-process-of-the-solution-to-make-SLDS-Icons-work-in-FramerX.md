The standard Icon component from the react library is failing to function in FramerX.

Implementing a workaround using [the library recommended by Addison](https://github.com/iKettles/framer-svg-component-generator)

The library generates components that can be consumed by FramerX. Obviously, the default conversion was going to fail for us as our icon names contain values like "new", "delete" and others which are keywords in JavaScript.

In addition to keywords, some icons are duplicated in different categories and potentially have different fill colors.

## Solution
### 1. Adding a suffix to all SVG files "$filename**_icon**.svg"

    for dirs in */; do
        cd "$dirs"
        for file in *.svg; do
            mv "$file" "${file%.svg}_icon.svg"
        done
        cd ..
    done

### 2. Running the framer-svg-component-generator command for each directory

### 3. For each folder, update the Icon.tsx to ${Category}Icon.tsx

### 4. For each updated file, also update its inner references of the "Icon" string to the above name. (Manually)

### 5. Making the "Fill" property control work
    sed -i 's/\"#fff\"/\{props.fill\}/g' *.tsx

### 6. Removing "_icon" from the composite component files. 
We had to add the suffix in step 1 to prevent conflicts with JS and duplicates.
 

