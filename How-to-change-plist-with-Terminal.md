
## Workflow
```
% defaults read > before
% defaults read > after && diff before after
```

## Examples

### Enable snap-to-grid for icons on the desktop and in other icon views:
#### Output from defaults read > after
    "com.apple.finder" =     {
        DesktopViewSettings =         {
            IconViewSettings =             {
                arrangeBy = grid;
                backgroundColorBlue = 1;
                backgroundColorGreen = 1;
                backgroundColorRed = 1;
                backgroundType = 0;
                gridOffsetX = 0;

#### Change with PlistBuddy:
/usr/libexec/PlistBuddy -c "Set :DesktopViewSettings:IconViewSettings:arrangeBy grid" ~/Library/Preferences/com.apple.finder.plist


### 
#### Output from defaults read > after
    "com.apple.Terminal" =     {
        ...
        "Window Settings" =         {
            ...
            Pro =             {
                ...
                shellExitAction = 1;
                type = "Window Settings";
            };

#### Change with PlistBuddy:
/usr/libexec/PlistBuddy -c "Set :Window\ Settings:Pro:shellExitAction 1" ~/Library/Preferences/com.apple.Terminal.plist
