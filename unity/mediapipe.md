#

- MediaPipe Unity Plugin
- UnityHubからだとカメラの映像がUnityまで届かない？からUnityを直接起動する（Macだとなる？）
  - /Applications/Unity/Hub/Editor/6000.0.58f2/Unity.app/Contents/MacOS/Unity -projectPath "Unityプロジェクトのパス"
  - 6000.0.58f2の部分は自分のバージョンにする
- [face_landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)　これがなんでないのかよくわからん
  - .task を .byte にしてAssetsに置く
  - 下記コードでもだいじょぶそう


```
        string modelPath = System.IO.Path.GetFullPath(
            "Packages/com.github.homuler.mediapipe/PackageResources/MediaPipe/face_landmarker_v2_with_blendshapes.bytes"
        );
```
