## Error
![image](https://user-images.githubusercontent.com/83798502/234444011-544c1689-007b-405e-be37-9b1627506281.png)
![image](https://user-images.githubusercontent.com/83798502/234444029-35031114-275d-40c4-b66e-4788d8429837.png)

## Solution
1. In your Xcode project navigator, select Pods.
2. Under Targets, select React-Codegen
3. Set the window to Build Settings
4. Under Deployment, set iOS Deployment Target to 12.4
5. Clean project and rebuild: Product > Clean Build Folder, Product > Build

![image](https://user-images.githubusercontent.com/83798502/234444045-9ebdc7e5-4937-4906-85f5-c272dd114dc0.png)

## Source
https://stackoverflow.com/questions/72729591/fbreactnativespec-h-error-after-upgrading-from-0-68-x-to-0-69-0/75915794#75915794

## Solution 2
Podfile edit
https://github.com/travis-mark/lrn/commit/015854716feadd61a904d5a603b027426472f863