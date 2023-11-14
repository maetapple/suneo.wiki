# Summary
２種類のSkeletonをEditor操作で生成するための解説です。

### `SpriteSkeleton`
- 3D空間で扱うためのSkeleton
- Spine.SkeletonAnimationがベース

### `ImageSkeleton`
- Canvas上で扱うためのSkeleton
- Spine.SkeletonGraphicがベースで

![ss01](https://cloud.githubusercontent.com/assets/4693699/26641785/a2a96248-4666-11e7-9783-a990bce0ef90.png)


# Asset
![ss06](https://cloud.githubusercontent.com/assets/4693699/26641794/a65fd408-4666-11e7-9287-d38e52917dd5.png)

### A. 必要なファイル (Spineから出力したもの)
- spineboy (.png)
- spineboy.atlas (.txt)
- spineboy-data (.json)

### B. AをUnityに取り込んだら自動生成されるファイル
- spineboy-data_SkeletonData (.asset)
- spineboy_Atlas (.asset)
- spineboy_Material (.mat)


# SpriteSkeleton
### Sceneに配置
- GameObject 作成
- AddComponent `SpriteSkeleton`. 同時に以下が追加されます
  - Skeleton Mesh
  - Mesh Renderer
  - Skeleton Animation

### Spine.SkeletonDataAsset を使ってSpineデータを読み込む
- `Skeleton Animation` の `SkeletonData Asset` に Asset B の spineboy-data_SkeletonData をセット

### Suneo.SkeletonLoader を使ってSpineデータを作成、読み込む
- AddComponent `SkeletonLoader`
- `SkeletonLoader` の各項目に Asset A のファイルをセット
- `Load with Assets` ボタンを押す

セットされたAssetを基にSkeletonDataAssetを作成し、それを読み込みます。

### Inspector
![ss02](https://cloud.githubusercontent.com/assets/4693699/26641786/a2ac9fee-4666-11e7-867c-15ff3ec7e1c2.png)


# ImageSkeleton
### Sceneに配置
- GameObject 作成
- AddComponent `ImageSkeleton`. 同時に以下が追加されます
  - Canvas Renderer
  - Skeleton Graphic

### Spine.SkeletonDataAsset を使ってSpineデータを読み込む
- `Skeleton Graphic` の `SkeletonData Asset` に Asset B の spineboy-data_SkeletonData をセット

### Suneo.SkeletonLoader を使ってSpineデータを作成、読み込む
SpriteSkeleton 同様

### Inspector
![ss03](https://cloud.githubusercontent.com/assets/4693699/26641787/a2bae626-4666-11e7-99fc-56b1a5ce5f13.png)

