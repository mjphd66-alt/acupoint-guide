# 经络穴位速查 · Acupuncture & Meridian Point Reference

一个可离线、也可在线访问的中医经络穴位查询工具。纯静态页面，无后端、无追踪，打开即用。

**在线访问：** https://mjphd66-alt.github.io/acupoint-guide/

## 功能

| 模块 | 说明 |
| --- | --- |
| 穴位查询 | 110 个常用穴（十四经 + 经外奇穴），含标准定位、简便取穴、主治、按摩手法、禁忌 |
| 体表图谱 | 全身穴位古图（正/背面切换）、真人穴位模型照片对照，点图放大看穴名 |
| 经络循行 | 十二经脉 + 任督二脉，白话循行路线、主治概要，每经配古代循行图 |
| 症状速查 | 31 组常见不适（头痛、失眠、落枕、腰痛、胃胀、便秘、痛经等）配穴组合 |
| 取穴与手法 | 手指同身寸图解、骨度分寸表、8 种按摩手法、安全须知 |
| 收藏 | 本地存储，不用登录 |

搜索支持穴名、拼音、编号与主治症状，例如 `合谷`、`zusanli`、`失眠` 都能直接命中。

## 本地运行

直接双击 `index.html` 即可，无需服务器。

## 安全提示

内容仅供日常保健参考，**不能替代医生诊断与治疗**。急症请及时就医。艾灸、针刺、放血等操作请勿自行操作。孕期禁用穴（合谷、三阴交、肩井、昆仑、至阴、次髎等）已在页面中标红提示。

## 技术说明

- 单文件页面（`index.html`）+ 静态图片目录（`assets/`），无构建步骤
- 图片路径为相对路径，在 GitHub Pages 子路径下可正常加载
- 收藏数据存于浏览器 localStorage，不上传任何服务器

## 图片来源与授权

页面中的经络图、穴位图均来自 Wikimedia Commons 的 Wellcome Collection 藏品（CC BY 4.0），明代针灸铜人照片为 Gary Todd 拍摄的 CC0 图片。已做 WebP 压缩处理。完整清单如下：

| `assets/mer-lu.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_lung_channel_of_hand_taiyin,_Chinese_Wellcome_L0037830.jpg) |
| `assets/mer-li.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_large_intestine_channel_of_hand_yangming_Wellcome_L0037489.jpg) |
| `assets/mer-st.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_stomach_channel_of_foot_yangming,_Chinese_Wellcome_L0037487.jpg) |
| `assets/mer-sp.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_spleen_channel_of_foot_taiyin,_Chinese_Wellcome_L0037485.jpg) |
| `assets/mer-ht.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_heart_channel_of_hand_shaoyin,_Chinese_Wellcome_L0037816.jpg) |
| `assets/mer-si.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_small_intestine_channel_of_hand_taiyang_Wellcome_L0037818.jpg) |
| `assets/mer-bl.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_bladder_channel_of_foot_taiyang,_Chinese_Wellcome_L0037820.jpg) |
| `assets/mer-ki.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_kidney_channel_of_foot_shaoyin,_Chinese_Wellcome_L0037822.jpg) |
| `assets/mer-pc.webp` | CC BY 4.0 | Unknown authorUnknown author | [原图](https://commons.wikimedia.org/wiki/File:Chinese_MS_acu-moxa_point_chart;_Pericardium_channel_Wellcome_L0039524.jpg) |
| `assets/mer-te.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_sanjiao_channel_of_hand_shaoyang,_Chinese_Wellcome_L0037823.jpg) |
| `assets/mer-gb.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_gall_bladder_channel_of_foot_shaoyang_Wellcome_L0037825.jpg) |
| `assets/mer-lr.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_liver_channel_of_foot_jueyin,_Chinese_Wellcome_L0037826.jpg) |
| `assets/mer-cv.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_renmai_(the_Director_Vessel)_Wellcome_L0037828.jpg) |
| `assets/mer-gv.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart,_dumai_(Governor_Vessel),_Chinese_Wellcome_L0037827.jpg) |
| `assets/wholebody.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Anterior_and_posterior_whole-body_acu-moxa_charts,_Chinese_Wellcome_L0037879.jpg) |
| `assets/figure.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_Figure_Wellcome_L0043761.jpg) |
| `assets/woodmodel.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Wooden_acupuncture_model,_Asia,_1600s._Front_detail_view_of_Wellcome_L0057956.jpg) |
| `assets/statue.webp` | CC0 | Gary Todd from Xinzheng, China | [原图](https://commons.wikimedia.org/wiki/File:Ming_Bronze_Acupuncture_Statue_(9834291045).jpg) |
| `assets/arm.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_points_and_meridians._The_arm._Wellcome_L0035005.jpg) |
| `assets/foot.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_points_and_meridians._The_foot_Wellcome_L0043616.jpg) |
| `assets/chest.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart_of_chest_and_abdomen,_17th_C._Chinese_Wellcome_L0034709.jpg) |
| `assets/headfront.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart_of_front_of_head,_17th_C._Chinese_woodcut_Wellcome_L0034707.jpg) |
| `assets/headback.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_chart_of_back_of_head,_17th_C._Chinese_woodblock_Wellcome_L0034708.jpg) |
| `assets/headside.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Channels_and_acupoints_of_side_of_head,_neck_and_shoulder_Wellcome_L0037862.jpg) |
| `assets/torsoside.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Channels_and_points_of_the_side_of_the_torso,_general_chart_Wellcome_L0037864.jpg) |
| `assets/threeyin.webp` | CC BY 4.0 | Wellcome Collection | [原图](https://commons.wikimedia.org/wiki/File:Three_hand_yin_channels_and_their_acupoints,_general_chart_Wellcome_L0037865.jpg) |

## 免责声明

本项目为个人学习整理的科普工具，不构成医疗建议。穴位定位以国家标准《腧穴名称与定位》通行表述整理，实际操作请以专业医师指导为准。
