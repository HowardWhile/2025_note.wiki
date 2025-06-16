# Pinocchio
https://github.com/stack-of-tasks/pinocchio

## 環境安裝

這邊用的是python版本建議用conda來安裝

```shell
conda create -n pin_env python=3.10 -y
conda activate pin_env
conda install pinocchio -c conda-forge
```

 ✅ 驗證是否安裝成功

```shell
conda activate pin_env
python -c "import pinocchio; print(pinocchio.__version__)"
```

## 運行範例程式

### 下載

下載版本庫 方法一 `--recursive` 一行指令完成

```shell
git clone --recursive https://github.com/stack-of-tasks/pinocchio.git
```

下載版本庫 方法二 `git submodule` 如果你已經 clone 完但忘了加 `--recursive`

```shell
git clone https://github.com/stack-of-tasks/pinocchio
cd pinocchio
git submodule update --init --recursive
```

>Pinocchio 使用了 `git submodules` 來管理一些外部套件，例如：
>
>- `eigenpy`
>- `hpp-fcl`
>- `example-robot-data` 等
>
>如果你沒加 `--recursive`，這些子模組資料夾會是空



### 運行範例

#### 範例1 [Loading the model](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/devel/doxygen-html/md_doc_2b-examples_2a-model.html)

```shell
conda activate pin_env
cd pinocchio
python ./examples/overview-urdf.py
```

此範例程式展示如何使用

- 讀取一個機器人 URDF 模型（預設為 UR5 機械手臂）
- 隨機生成一組合法的關節角度（joint configuration）
- 執行**前向運動學（Forward Kinematics）**
- 印出每個關節在世界座標系中的位置（X, Y, Z）

此程式為快速驗證 URDF 模型與運動學流程是否正常的簡易範例，亦可作為後續視覺化與控制開發的基礎。



#### 範例2 [Geometry models](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/devel/doxygen-html/md_doc_2b-examples_2ab-geometry-models.html)

```shel
conda activate pin_env
cd pinocchio
python ./examples/geometry-models.py
```

此範例展示如何使用 **Pinocchio** 載入包含碰撞與視覺幾何的機器人模型（預設為 UR5 機械手臂），並執行以下步驟：

- 載入 URDF 並建立運動學模型、碰撞模型與視覺模型
- 隨機產生一組合法的關節組合（joint configuration）
- 執行**前向運動學（forward kinematics）**
- 計算並列印出：
  - 各關節的空間位置（Joint placements）
  - 各碰撞物件的空間位置（Collision object placements）
  - 各視覺物件的空間位置（Visual object placements）



#### 範例3 [Display a model using Meshcat](https://gepettoweb.laas.fr/doc/stack-of-tasks/pinocchio/devel/doxygen-html/md_doc_2b-examples_2display_2b-meshcat-viewer.html)

記得要先為 conda 建立的 `pin_env` 環境 安裝 `meshcat` 與錄製影片工具

```shell
apt install ffmpeg
```

```shell
conda activate pin_env
pip install meshcat imageio imageio-ffmpeg
```

```shell
conda activate pin_env
cd pinocchio
python ./examples/meshcat-viewer.py
```

本範例展示如何使用 [Meshcat](https://github.com/rdeits/meshcat-python) 透過 Pinocchio 對 **Solo 四足機器人**進行即時模擬與視覺化，包括：

- 載入 URDF 並顯示機器人模型於 Meshcat 瀏覽器視窗
- 動態顯示兩個機器人的不同姿態（如重疊與位移對比）
- 將機器人主體的 Mesh 轉為凸包（convex shape）並以自訂材質渲染
- 計算 Forward Kinematics 並即時顯示某些腳部的速度向量
- 進行簡單的物理模擬（使用 ABA 動力學解算），模擬 100 步驟的動作演化
- 將動畫錄製為影片 `leap.mp4`



