## Setup on IOS

1. Add pod in project `\ios\`

`pod init`

2. Open Podfile we can use hotkey `vi Podfile` and then add

`pod 'React', :path => '../node_modules/react-native'`

`pod 'react-native-sqlite-storage', :path => '../node_modules/react-native-sqlite-storage'`

3. Refresh the Pods installation

`Pod install`


