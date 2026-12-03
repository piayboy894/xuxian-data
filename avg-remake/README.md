# AVG-Remake Blender 制作源

[AVG-Remake](https://github.com/piayboy894/AVG-Remake) 的原生 Blender 文件保存在 [blender](blender/) 下。目录沿用游戏仓库的相对路径。

初次同步取自 [AVG-Remake main 的 dcf93ec 提交](https://github.com/piayboy894/AVG-Remake/commit/dcf93ec8d6a00fdda898755aaef37c058ee0b28a)。日常在游戏工作区编辑和导出，新增或改动源文件时同步到这里。重建命令和运行资源仍在游戏仓库。

原田家的整屋组合、单件家具和定制木作三视图已同步到 [4.0.528 的书椅、床铺与楼板剖面](https://github.com/piayboy894/AVG-Remake/commit/c1ed8d81daf60cd65c5234b889311f8e1faff5f5)。Blender 中打开 Room layout 可查看全屋，编辑单件时切换到对应的场景。游戏仓库保存免费模型来源、制作脚本和导出说明。

环席议事厅的 Blender 制作源已更新到 [4.0.522 的场景文字版本](https://github.com/piayboy894/AVG-Remake/commit/e91ac0741eb9e121c2d80b47f238a8323625481d)，内嵌的仪表图集沿用游戏中的 Maku Gothic 字样。

贝雷帽的 [CC0 许可和来源](blender/art_source/female_characters/heroine2/source/cc0_beret/)随文件保留。游戏只从该原件取网格，原始颜色贴图未随游戏源文件收录。

四款现代住宅已同步至 [4.0.529 的住宅窗景与山墙收口](https://github.com/piayboy894/AVG-Remake/commit/76de1423b201f7c62318e8ece9d1f20481a70f36)。文件内保留庭院枫的灰阶枝叶图集，窗内陈设位于各自的 Interior 物件组。

咖啡店地下囚禁室的[设施与家具制作源](blender/art_source/cafe_cellar/detention/Detention_Fittings.blend)及[钢板门装配源](blender/art_source/cafe_cellar/steel_service_door.blend)对应 [AVG-Remake 4.0.553](https://github.com/piayboy894/AVG-Remake/commit/45fa7a77a8f2e1b15e8534876625fcbf41d75bc1)。钢板门可单独编辑固定门框、门扇和墨线材质。三组铰链的铆接翼与活动轴套相连，绕轴销在门框凹位内转动。

[4.0.577 暂停终端照明](https://github.com/piayboy894/AVG-Remake/commit/a51fe991a01015d20f50ca9440f68c0545585ab7)收窄玻璃开口，调整主光与补光。源场景的白色发光面用于测量机壳反光，制作脚本分别导出熄屏与白屏的正面照明。

[4.0.578 暂停终端照明](https://github.com/piayboy894/AVG-Remake/commit/4b41cd830f6e07ca739d4face2917645109487e6)增加机柜安装耳、折边壁板和百叶深度。机房光源在同一个 Blender 文件内，制作脚本导出室内 HDR 反射环境和屏光响应。

[4.0.579 暂停机柜表面与显示层](https://github.com/piayboy894/AVG-Remake/commit/ca013d2597cc0489af2077ff611b5a628d32d488)更新机壳宽折面、中央按键和渐变灯面。制作脚本从三个观察方向采样机柜表面，暂停时由实际视线决定反射。

[4.0.582 暂停终端机壳与屏幕收边](https://github.com/piayboy894/AVG-Remake/commit/9e1aa0d04b7656dcbd42868c18b06c6854b31267)更新右上、左下的连续机壳折面与内框表面光照。Blender MCP 校准折面并保存制作源。

[4.0.583 暂停台磁盘舱](https://github.com/piayboy894/AVG-Remake/commit/b1e96cde0d11273a2b705f586192417c67afb417)按原机壳左侧盖板轮廓成型的内舱、发光导轨与磁盘。两项悬浮投影位于游戏原生场景。

[4.0.586 暂停机柜磁盘槽光学内腔](https://github.com/piayboy894/AVG-Remake/commit/cce9ef399fbc1d3cd8d7f2578514f69e3feabac3)保留斜面内壁、遮光唇、曲面扩散片和光栅隔片。瞬时出射光在 Godot 原生场景中装配。

4.0.595 的机柜磁盘键座、活动键帽和灯窗来自 [AVG-Remake 主线提交 c843d8bf](https://github.com/piayboy894/AVG-Remake/commit/c843d8bf9ecad0c0e0e66ff802c7a3765a53849a)。

4.0.596 的舱盖竖键与托盘回折箭头键来自 [AVG-Remake 主线提交 0bac9564](https://github.com/piayboy894/AVG-Remake/commit/0bac956484a2e19133f1effdb847e8d68fce8613)。

4.0.597 的磁盘托盘、双腔壳体与活动防尘门来自 [AVG-Remake 主线提交 561e3c21](https://github.com/piayboy894/AVG-Remake/commit/561e3c21347bbd307ea59419d0069493b80b5de8)。

4.0.598 更新磁盘匣导轨、分页键和检修开口。[游戏主线 449904eb](https://github.com/piayboy894/AVG-Remake/commit/449904eb839e8f3cd41e6bfe4d5109b25f8e732e)

4.0.600 更新磁盘舱后腔内衬与侧导向面。[游戏主线 a7d10a06](https://github.com/piayboy894/AVG-Remake/commit/a7d10a062d62a69253c8464bcdb6715f5afb584c)

4.0.610 机柜设置齿轮的可编辑源包含十二齿转子、紧定螺钉、固定轴座和原始钢面贴图。[游戏主线 e5c9f54a](https://github.com/piayboy894/AVG-Remake/commit/e5c9f54a8583d63dc868595871942139fbdf4ff7)

4.0.611 机柜设置齿轮的可编辑源包含十二枚平顶齿、银色外圈、石墨凹盘与封闭轴帽。[游戏主线 aa74974b](https://github.com/piayboy894/AVG-Remake/commit/aa74974b9cc654eb71ffd38bc4744ff4ffc5f850)

4.0.617 存档磁盘与四槽读写机柜。可编辑源含连续冲压盘壳、滑盖、圆孔轴盘、前后角灯和贯通槽口。[游戏主线 530f8996](https://github.com/piayboy894/AVG-Remake/commit/530f89968c8a728ae1eb63958537b72a366dce66)
