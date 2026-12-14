# 经络穴位速查 · Acupuncture & Meridian Point Reference

一个可离线、也可在线访问的中医经络穴位查询工具。纯静态页面，无后端、无追踪，打开即用。

**在线访问：** https://mjphd66-alt.github.io/acupoint-guide/

## 功能

| 模块 | 说明 |
| --- | --- |
| 穴位查询 | 110 个常用穴（十四经 + 经外奇穴），含标准定位、简便取穴、主治、按摩手法、禁忌；**45 个常用穴配有真人取穴彩图**（卡片带「取穴图」标记），点开穴位即可见、同穴多张时并列展示，可放大；其余经穴附所属经络的真人彩图 |
| 体表图谱 | 默认展示**彩色真人经络取穴图**（十四经可下拉切换），并保留黑白全身图（正/背面切换）与真人模型对照；新增**真人取穴图库**，33 张局部取穴图集中展示，点图放大、点名看详情 |
| 穴位图谱 | 十四经**彩色真人经络图** + 21 张**真人彩色解剖定位图**（背部脏腑剖面 / 头面颈 / 上肢手部），点图放大 |
| 写实彩图 | 130 张**真人取穴彩图**（原有 95 张 + 本次从《真人穴位.docx》新增 35 张），按「头面颈 / 上肢手 / 下肢足 / 躯干 / 耳穴 / 经络示意」及四组「补充 · 头面颈项 / 胸腹腰背 / 上肢手部 / 下肢足部」分类；同穴多图都留、重复图去重，点图放大、点穴名看详情；穴位详情里也会汇总该穴的所有取穴图 |
| 经络循行 | 十二经脉 + 任督二脉，白话循行路线、主治概要，每经配**彩色真人取穴图**并附古代循行图对照 |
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

页面中的黑白经络古图来自 Wikimedia Commons 的 Wellcome Collection 藏品（CC BY 4.0），明代针灸铜人照片为 Gary Todd 拍摄的 CC0 图片（用于体表图谱对照与经络循行古图对照）。机器可读的完整署名清单见 `assets/credits.json`。

原「写实彩图」板块的 12 张 Wikimedia 场景照片已按用户要求移除；「穴位图谱」板块的黑白古籍图也已换成用户提供的真人彩图。两个板块现在全部使用用户提供的中医彩图资料。

另有一组 **14 张彩色真人经络取穴图**（`assets/merg-*.webp`，按十四经命名；其中十二正经图为 1080px 高清版；另有 `face-color.webp` 面部彩图）来自用户提供的中医经络彩图资料（原载于网络科普文章），仅用于个人学习整理，已压缩为 WebP。这些彩图用于穴位详情、经络循行与体表图谱，图中沿经络标注穴名，供建立直观印象，精确定位仍以文字描述为准。

此外新增 **21 张真人彩色解剖定位图**（`assets/caise-*.webp`，分背部脏腑剖面 7 张、头面颈 6 张、上肢手部 8 张），来自用户提供的《穴位彩图》资料，用于「穴位图谱」板块。

以及 **130 张单穴真人取穴彩图**，用于「写实彩图」板块：其中 33 张为已核对穴名、与网页穴位一一对应的专属图（`assets/acu-*.webp`，如 `acu-LI4.webp`=合谷，同时展示在穴位详情顶部与体表图谱图库），另外 62 张来自《穴位图》《穴位图2》中此前未用上的图（`assets/pt-*.webp`），以及本次从用户提供的《真人穴位.docx》新增的 35 张（`assets/rz-*.webp`，按头面颈项 / 胸腹腰背 / 上肢手部 / 下肢足部分组，逐张识别图上穴名并与网页穴位建立对应，同穴多图在穴位详情中并列展示）。完全相同的图片已去重（只留一张），同一穴位的不同图片均予保留以便对照定位，文档中的电商广告图已剔除。均为网络科普资料配图，仅作个人学习整理。古籍图完整清单如下：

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

### 写实彩色照片（新增 12 张）

| 文件 | 许可 | 作者 | 原图 |
| --- | --- | --- | --- |
| `assets/photo-meridian-color.webp` | CC BY-SA 4.0 | Christina Kung | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture.jpg) |
| `assets/photo-hegu.webp` | CC BY-SA 3.0 | Mk2010 | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_point_Hegu_(LI_4).jpg) |
| `assets/photo-hand-needle.webp` | CC BY-SA 2.0 | Lars Plougmann | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_(812874290).jpg) |
| `assets/photo-foot-needle.webp` | CC BY-SA 4.0 | Joy Walraven | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_Needles_in_a_Foot_-_Joy_Walraven.jpg) |
| `assets/photo-ear.webp` | CC BY-SA 4.0 | Sayoshi24 | [原图](https://commons.wikimedia.org/wiki/File:Auriculotherapie.jpg) |
| `assets/photo-face.webp` | CC BY-SA 3.0 | Nargis | [原图](https://commons.wikimedia.org/wiki/File:Cosmetic_Acupuncture_Treatment_session.JPG) |
| `assets/photo-scalp.webp` | Public domain | U.S. Army / Spc. B. J. Smith Dutton | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_U.S._Army_Afghanistan.jpg) |
| `assets/photo-session.webp` | CC BY 3.0 | Michael Gäbler | [原图](https://commons.wikimedia.org/wiki/File:Acupuncture_in_the_hospital_room_in_Qingdao_in_July_1983.jpg) |
| `assets/photo-moxa-floss.webp` | CC0 | WolfgangMichel | [原图](https://commons.wikimedia.org/wiki/File:Moxa-samples-from-Japan.jpg) |
| `assets/photo-moxa-stick.webp` | CC BY-SA 3.0 | Markgran | [原图](https://commons.wikimedia.org/wiki/File:Moxibustion.jpg) |
| `assets/photo-moxa-cup.webp` | CC BY-SA 4.0 | 云在动 | [原图](https://commons.wikimedia.org/wiki/File:%E9%9B%B7%E7%81%AB%E7%81%B8.jpg) |
| `assets/photo-moxa-session.webp` | Public domain | Juhu（署名推定） | [原图](https://commons.wikimedia.org/wiki/File:Accupuncture_and_moxing.jpg) |

## 免责声明

本项目为个人学习整理的科普工具，不构成医疗建议。穴位定位以国家标准《腧穴名称与定位》通行表述整理，实际操作请以专业医师指导为准。
