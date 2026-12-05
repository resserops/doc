# Windows

## 1 使用 KMS 工具激活 Windows

屏幕右下角显示“激活 Windows”水印，说明当前 Windows 系统未激活

![activation watermark](assets/windows-activation-watermark.png)

## 1.1 下载 KMS_VL_ALL 工具

1. 打开浏览器，进入 My Digital Life 论坛：https://forums.mydigitallife.net

2. 网页右上角登录或注册

   ![mdl login](assets/windows-mdl-login.png)

3. 进入“MDL Projects and Applications”版块

   ![mdl projects and applications](assets/windows-mdl-projects-and-applications.png)

4. 进入“KMS and other tools”版块

   ![mdl kms and other tools](assets/windows-mdl-kms-and-other-tools.png)

5. 进入“KMS_VL_ALL”主题贴

   ![mdl kms vl all thread](assets/windows-mdl-kms-vl-all-thread.png)

6. 下滑网页找到“AIO standalone script”，单击任意 Mirror 链接下载 KMS_ML_ALL 压缩包

   ![mdl kms vl all download link](assets/windows-mdl-kms-vl-all-download-link.png)

7. 打开 PowerShell 终端，输入以下命令校验压缩包，文件名、`SHA-1`值和`SHA-256`值应和第 5 步网页中显示**完全一致**

   ```powershell
   Get-FileHash "D:\Downloads\KMS_VL_ALL_AIO-55.7z" -Algorithm SHA1   | Format-List
   Get-FileHash "D:\Downloads\KMS_VL_ALL_AIO-55.7z" -Algorithm SHA256 | Format-List
   ```

   **注意：**校验时，将`D:\Downloads\KMS_VL_ALL_AIO-55.7z`替换为压缩包的实际路径

## 1.2 添加 Windows Defender 排除项

1. 关闭 360 安全卫士、卡巴斯基等第三方杀毒软件

2. 找到右下角任务栏盾牌图标![shield icon](assets/windows-shield-icon.png)，进入”Windows 安全中心”

2. 切换到左侧“病毒和威胁防护”标签，选择“‘病毒和威胁防护’设置”下的“管理设置”

   ![virus threat protection settings](assets/windows-virus-threat-protection-settings.png)

3. 选择“排除项”下的“添加或删除排除项”

   ![exclusions list](assets/windows-exclusions-list.png)

4. 若弹出“你要允许此应用对你的设备进行更改吗？”窗口，选择“是”

5. 单击“添加排除项”，选择“文件夹”，将 KMS_VL_ALL 压缩包所在路径添加至排除项

   ![add exclusion folder](assets/windows-add-exclusion-folder.png)

6. 已添加的排除项应显示在“添加排除项”按钮下方

   ![added exclusion](assets/windows-added-exclusion.png)

## 1.3 激活 Windows

1. 将下载的 KMS_VL_ALL 压缩包**解压到当前文件夹（添加到排除项的文件夹）**

2. **管理员身份**打开解压得到的`KMS_VL_ALL_AIO.cmd`脚本

3. 若提示以下“安全警告”，选择“运行”

   ![kms vl all security warning](assets/windows-kms-vl-all-security-warning.png)

4. 若弹出“你要允许此应用对你的设备进行更改吗？”窗口，选择“是”

5. 无视屏幕右下角弹出的“发现威胁”通知

   ![threat detected notification](assets/windows-threat-detected-notification.png)

6. 进入 KMS_VL_ALL 脚本后，按`2`键安装**激活自动续期**功能。脚本每次激活 Windows 180 天，使用**自动续期**可在到期前自动重新激活，避免每隔半年需要手动激活

   ![kms vl all main menu](assets/windows-kms-vl-all-main-menu.png)

7. 稍作等待，直到屏幕提示`Press any key to contine`，按任意键返回主菜单

   ![kms vl all activation auto renewal installed](assets/windows-kms-vl-all-activation-auto-renewal-installed.png)

8. `Activate`选项模式应从`[Manual Mode]`变成图中的`[Auto Renewal Mode]`。按`1`键激活 Windows

   ![kms vl all main menu auto renewal mode](assets/windows-kms-vl-all-main-menu-auto-renewal-mode.png)

9. 稍作等待，脚本会逐个激活 Windows 系统及已部署的 Office 软件。直到屏幕提示`Press any key to contine`，按任意键返回主菜单

   ![kms vl all activated](assets/windows-kms-vl-all-activated.png)

10. 已完成激活，屏幕右下角的“激活 Windows”水印应消失，按`0`键退出

11. 打开 PowerShell，使用以下命令查询激活状态及许可证过期时间

    ```powershell
    slmgr.vbs /xpr
    ```

    弹窗显示批量激活将于 180 天后过期

    ![slmgr xpr](assets/windows-slmgr-xpr.png)
