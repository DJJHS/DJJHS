# 影之刃零「蜜蕾烛谣」模组交接

更新时间：2026-12-06（Asia/Shanghai）

## 目标与当前状态

把 `C:\Users\l1871\Desktop\reference` 中的「蜜蕾烛谣_by_卡拉彼丘」**进阶后-粉**模型适配为《影之刃零》主角魂的角色替换模组。用户已确认有权利方明确授权；无需再次询问授权。

源模型已解析，当前游戏版本映射文件已导出并通过 PbzExport 识别。目标角色骨架、身体和头部资源已导出。**模组本体还没有完成：尚未完成模型专用适配、UE 导入、cook、容器构建或游戏内验证；目前没有新 PAK 安装。**

## 先看这些文件

- 当前状态与历史：[work/PROJECT_STATE.md](../work/PROJECT_STATE.md)
- 输入和版本锁：[work/source-lock.json](../work/source-lock.json)
- 蜜蕾模型适配草案：[work/milai_builder_design.md](../work/milai_builder_design.md)
- 骨架清单：[work/milai_rig_summary.md](../work/milai_rig_summary.md)，机器可读版 `work/milai_rig.json`
- 表情审计：`work/milai_morphs.json`
- 材质审计：`work/milai_material_report.json`
- 模型预览：[Milai_advanced_pink_preview.png](Milai_advanced_pink_preview.png)
- 本目录内的 `Mappings_PBZ_26936481.usmap` 是当前游戏映射文件副本。

## 当前游戏临时状态（优先处理）

最近检查时 PBZ 进程仍运行（主进程 PID 46736，启动于 2026-12-06 13:36:45）。用户自行启动和关闭游戏；不要替用户启动、关闭或置前游戏。**游戏运行时不要修改游戏目录文件。**

为了使用游戏已有的 UE4SS 映射导出功能，临时启用了 `Keybinds`，并把 `DumpUSMAP` 快捷键从 Ctrl+小键盘6 改为 Ctrl+F6。原始文件已逐字节备份：

- `D:\SteamLibrary\steamapps\common\PBZ\platform\steam\ue4ss\Mods\mods.txt.codex-backup-20261206`（原文件 SHA-256：`40D0144F606F52FBD74BD29E9A277F6C31B30542B2BD093EC2E80E2818ABEFE5`）
- `D:\SteamLibrary\steamapps\common\PBZ\platform\steam\ue4ss\Mods\Keybinds\Scripts\main.lua.codex-backup-20261206`（原文件 SHA-256：`297DD6F7F560E1CEBC15CD4509AD481495D9179F5758A8034BE4C417A369803A`）

Ctrl+F6 已触发映射生成多次。UE4SS 日志报告 `Mappings Generation Completed Successfully!`，最后一次有 2 个未解析枚举以整数写出。输出：

`D:\SteamLibrary\steamapps\common\PBZ\platform\steam\ue4ss\ProjectPBZ-5.7.4-304629+d7d6573d27c0-235d248e.usmap`

该文件已复制至 `D:\Tools\PBZ\tools\Mappings.usmap`，两份 SHA-256 一致：`A022894DF890C1F0A1B314375C8855F5F0C9C17DD62236687B66E379C34DF9F4`，大小 4,125,754 字节。使用它运行 PbzExport 后成功挂载 310,588 个文件并列出当前版 `Hun_Body_Simple`。

**恢复操作：**等用户关闭游戏后，把上述两个 `.codex-backup-20261206` 文件分别复制回原 `mods.txt` 和 `Keybinds\Scripts\main.lua`，校验哈希后再删除备份。保留 `D:\Tools\PBZ\tools\Mappings.usmap`。角色 PAK 和 UE4SS DLL 均不需要替换。

原 UE4SS DLL 已恢复为 Heybox 硬链接，SHA-256 为 `108BDC8D6A30F385CE6D40FA813F42F0AC81CE3C2756EBA864AD32DE85283E77`。六套现有 `zzz_Milfy*` IoStore 模组必须保留；用户当前角色 PAK 也不必卸载或换回。

## 不要重试的方案

- 不要再把 Dumper-7 DLL 改名覆盖 `UE4SS.dll`。之前这样做导致 `UE4SS.dll` 访问冲突（0xC0000005，偏移 `0xC6E20`），现已恢复原文件。
- 不要重试当前 JMap v0.2.0。显式 UObject 数组地址导致非法读；自动扫描在该游戏的自定义数组布局上除零崩溃。
- 曾尝试对运行中进程手动 LoadLibrary 注入 Dumper-7；工具报告加载成功，但进程随后消失、没有生成日志。不要再注入。
- 不要打印、复制或打包 `D:\Tools\PBZ\tools\aes.txt` 的内容；AES 密钥只留在本机。

## 目标游戏和已导出资源

- Steam App 4115450，buildid `26936481`，可执行版本 `CL-304629_JKS-17496`，引擎 UE 5.7.4。
- 映射输出版本名 `ProjectPBZ-5.7.4-304629+d7d6573d27c0-235d248e.usmap`。
- PbzExport、Oodle、密钥路径分别在 `D:\Tools\PBZ\tools\PbzExport`、`D:\Tools\PBZ\tools\oo2core_9_win64.dll`、`D:\Tools\PBZ\tools\aes.txt`。导出工具根目录：`D:\Tools\PBZ\extract\dumper_build_26936481`。
- 目标 `.skel.json` 位于 `D:\Tools\PBZ\extract\dumper_build_26936481\ProjectPBZ\Plugins\HuaShira\Content\Characters\Hero\...`。
- 目标 mesh 导出位于 `D:\Tools\PBZ\extract\dumper_build_26936481\models\HuaShira\Characters\Hero\Hero_Hun\...`；另有 `models_gltf\...\Hun_Body_Simple.glb`。
- 当前目标骨骼数：`Hun_Skin_Skeleton` 1,134；`Hun_Invs` 1,130；`Hun_Body_Simple` 264；`Hun_Head_New` 889；`Hun_Body_Climax` 1,130；少年骨架 1,240。
- `Hun_Body_Simple.uemodel` 和 `Hun_Head_New.uemodel` 导出成功。直接导出 `Hun_Invs` 失败，错误为 `Skeletal mesh has no LODs`；导出 `Hun_Skin_Skeleton.uemodel` 成功（78,241 字节）。可尝试将完整 `Hun_Skin_Skeleton.uemodel` 作为全骨架参考，而身体蒙皮仍须保留当前 `Hun_Body_Simple` 的全部 264 根骨。
- `Hun_Skin_Skeleton` 的 glTF skeleton-only 导出不支持；`Hun_Body_Simple.glb` 导出成功。

## 源模型

- 工作副本：`work\milai_source\Model.pmx`，随交接 ZIP 打包；源纹理也在该目录。
- 源模型：29,347 网格顶点、33,625 三角面、333 根 MMD 骨、33 个材质槽、54 个形态键（含 Basis）。
- 主躯干骨链：`腰 → 下半身 → 上半身 → 上半身1 → 上半身2 → 首 → 頭`；另外含大量头发、裙链和辅助骨。源头发/服饰辅助骨不能直接塞进目标骨架，须按空间和用途映射到目标骨。
- 有效面部键含眨眼、左右眨眼、眼型、情绪和假名口形；6 个无顶点变化键应剔除。详情见 `work\milai_morphs.json` 和设计草案。
- 33 个材质槽已分析；眼睛、瞳孔、眼高光、烛台水晶需保留高光；`目影` Alpha=0.6。不要把全部槽按名称直接合并。

## 本地构建环境

- Unreal Engine 5.7.4：`D:\UE-5.7.4\UE_5.7`
- .NET SDK 10.0.404，.NET 8 Runtime 8.0.34
- VS 2022 Build Tools 17.14.45，MSVC 14.44，Windows SDK 10.0.26100
- PBZModTools 插件已由 UBT 编译成功；Dumper-7 x64 Release 也编译成功，但上述替换/注入路径失败。
- Blender 5.2.5、MMD Tools 4.5.14、OpenCC 已在本机用于模型导入与分析。管线脚本通常面向 Blender 4.2 并使用 `io_scene_ueformat`；此前在工作区和 UE 安装目录搜索未找到该 addon，继续前应查已安装 Blender 扩展位置或准备 addon。
- 可参考 `work\pbz_mod_pipeline\portable-kits\phantom-blade-zero\scripts\blender\build_lenko.py`、`build_ff.py`，以及 `scripts\ue\ue_import_pbz.py`、`scripts\ue\lk\ue_import_pbz.py`。这些构建器含 Lenko/流萤专用服装变形，不能直接把它们用于蜜蕾。

## 建议接手顺序

1. 先确认 PBZ 是否仍运行；用户退出后恢复上述两个临时 UE4SS mod 配置文件。
2. 继续用当前映射导出目标蓝图、外观表、完整骨架/材质/重定向数据，并确认 `Hun_Skin_Skeleton.uemodel` 能被 Blender 读入。不要重做 AES 扫描或 Dumper 注入。
3. 建立蜜蕾专用 Blender 构建器：明确 33 个材质到身体/头/饰品分组；保留身体 264 根目标骨；做 MMD 辅助权重合并、目标人体骨适配、头部表情映射和可行的裙/发物理分段。不要套用 Lenko 的夹克缩短、口袋猪等几何修改。
4. 运行 UE 侧导入、材质、布料/形态和 cook；读回当前版本资产，检查骨骼合同、Morph、材质槽和 PAK 文件。
5. 只有真正 cook 并读回完成后，才能说 PAK 已完成。此时仍没有安装或游戏内验证。

项目手册可从 `work\pbz_mod_pipeline\AGENTS.md`、`PLAYBOOK.md` 和 `portable-kits\phantom-blade-zero\README.md` 继续阅读。用户低额度下的交接目标是让接手者直接从以上状态继续，避免再次安装工具、扫描 AES 或重复失败的 Dumper 流程。
