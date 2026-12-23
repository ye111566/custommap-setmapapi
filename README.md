<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8" />
    <title>CustomMap(add setmapapi)下载与文档站</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/atom-one-dark.min.css">
    <style>
        :root {
            /* --- 核心响应式字体设置 --- */
            /* 基础字体随屏幕宽度在 14px 到 18px 之间流式变动 */
            font-size: clamp(14px, 0.4vw + 13px, 18px);

            --bg: #05070d;
            --card: rgba(15, 20, 32, 0.96);
            --primary: #00ffff;
            --accent: #d946ef;
            --text: #ffffff;
            --text-muted: #b4c5e4;
            --code-bg: #090c14;

            --color-cpp: #3b82f6;
            --color-js: #eab308;
            --color-py: #10b981;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            font-family: "JetBrains Mono", "Segoe UI", "PingFang SC", "Microsoft YaHei", monospace;
            background: radial-gradient(circle at top, #0d1222, var(--bg));
            color: var(--text);
            min-height: 100vh;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* 背景网格装饰 */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image:
                linear-gradient(rgba(0, 255, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 255, 0.03) 1px, transparent 1px);
            background-size: 40px 40px;
            z-index: -1;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            /* 动态内边距：随屏幕宽度在 1rem 到 3rem 之间变化 */
            padding: clamp(1rem, 4vw, 3rem);
        }

        header {
            text-align: center;
            margin-bottom: 3rem;
        }

        h1 {
            font-size: clamp(1.8rem, 7vw, 3.2rem);
            font-weight: 800;
            background: linear-gradient(90deg, var(--primary), var(--accent), var(--primary));
            background-size: 200% auto;
            -webkit-background-clip: text;
            color: transparent;
            text-shadow: 0 0 30px rgba(0, 255, 255, 0.3);
            margin: 0 0 0.5rem 0;
        }

        h2 {
            font-size: clamp(1.3rem, 5vw, 1.8rem);
            color: var(--primary);
            margin-bottom: 1.2rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .subtitle {
            color: var(--text-muted);
            font-size: clamp(0.9rem, 3vw, 1.1rem);
            letter-spacing: 1px;
        }

        .glass {
            background: var(--card);
            backdrop-filter: blur(15px);
            border-radius: 16px;
            padding: clamp(1.2rem, 3vw, 2.5rem);
            margin-bottom: 2rem;
            border: 1px solid rgba(0, 255, 255, 0.15);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
        }

        .warning {
            border-left: 5px solid #ff9100;
            background: linear-gradient(90deg, rgba(255, 145, 0, 0.1), transparent);
        }

        /* 表格响应式容器 */
        .table-wrapper {
            width: 100%;
            overflow-x: auto;
            border-radius: 10px;
            background: rgba(0, 0, 0, 0.2);
            margin-top: 1rem;
            /* iOS 平滑滚动 */
            -webkit-overflow-scrolling: touch;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 700px;
            /* 强制表格在窄屏下可滚动 */
        }

        th,
        td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        th {
            color: var(--primary);
            font-size: 0.95rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            background: rgba(0, 255, 255, 0.05);
        }

        .download {
            padding: 6px 16px;
            border-radius: 6px;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            color: #fff !important;
            text-decoration: none;
            font-size: 0.85rem;
            font-weight: bold;
            display: inline-block;
            transition: 0.3s;
        }

        .download:hover {
            transform: scale(1.05);
            filter: brightness(1.1);
        }

        /* API 区块 */
        .api-block {
            margin-bottom: 2.5rem;
            padding-bottom: 2rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .api-block:last-child {
            border-bottom: none;
        }

        .api-block h3 {
            font-size: 1.25rem;
            margin-bottom: 0.8rem;
        }

        .api-name {
            color: var(--primary);
        }

        .code-container {
            background: var(--code-bg);
            border-radius: 10px;
            margin: 1rem 0;
            position: relative;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .code-header {
            padding: 8px 15px;
            font-size: 0.8rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.03);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .copy-btn {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: #fff;
            padding: 3px 8px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.7rem;
        }

        pre {
            margin: 0;
            padding: 1.2rem;
            overflow-x: auto;
            font-size: 0.95rem;
            /* 随根字体缩放 */
        }

        /* 标签页 */
        .tab-group {
            display: flex;
            gap: 8px;
            margin-bottom: 2rem;
        }

        .tab-btn {
            flex: 1;
            padding: 12px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 255, 255, 0.2);
            color: #fff;
            cursor: pointer;
            border-radius: 8px;
            font-weight: bold;
            font-size: 1rem;
            transition: 0.3s;
        }

        .tab-btn.active {
            background: rgba(0, 255, 255, 0.15);
            border-color: var(--primary);
            color: var(--primary);
        }

        footer {
            text-align: center;
            padding: 4rem 1rem;
            color: var(--text-muted);
            font-size: 0.85rem;
            opacity: 0.7;
        }

        /* 针对手机的小修补 */
        @media (max-width: 600px) {
            .tab-group {
                flex-direction: column;
            }

            .code-header {
                font-size: 0.75rem;
            }

            pre {
                padding: 0.8rem;
            }
        }
    </style>
</head>

<body>
    <div class="container">

        <header>
            <h1>CustomMap下载与文档</h1>
            <div class="subtitle">(add setmap api)</div>
        </header>

        <div class="glass warning">
            <h2>⚠️ 更新变动提示</h2>
            <p>
                自 <strong>CustomMap 1.4.0</strong> 起，本插件只提供 API。<br>
                开发者需调用接口实现功能，普通用户请安装customgetmap完成图片导入。
            </p>

            <!-- 相关插件分区 -->
            <div style="margin-top: 12px; padding-left: 8px; border-left: 3px solid #ccd8ff;">
                <p style="margin: 4px 0;"><strong>📦 相关插件：</strong></p>



                <p style="margin: 4px 0;">
                    🔹 CustomGetMap 辅助插件：
                    <a href="https://www.minebbs.com/resources/custom-get-map-custom-map.4050/" target="_blank"
                        style="color: #ccd8ff; text-decoration: underline;">
                        customgetmap（下载）
                    </a>
                </p>
                                <p style="margin: 4px 0;">
                    🔹 基岩版浏览器：
                    <a href="https://www.minebbs.com/resources/browser-custommap.10936/" target="_blank"
                        style="color: #ccd8ff; text-decoration: underline;">
                        browser‑custommap
                    </a>
                </p>

            </div>
        </div>
        <div class="glass">
            <h2>📦 历史版本库</h2>
            <p style="font-size: 0.9rem; color: var(--text-muted);">（右滑查看完整数据）</p>
            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            
                            <th>LeviLamina版本</th>
                            <th>BDS版本</th>
                            <th>custommap版本</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            
                            <td>26.60</td>
                            <td>26.60</td>
                            <td>26.60.0</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina26.60.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>26.51</td>
                            <td>26.51</td>
                            <td>26.51.1</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina26.51.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>26.20</td>
                            <td>26.20</td>
                            <td>1.4.1</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina26.20.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>26.10</td>
                            <td>26.10</td>
                            <td>1.4.0</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina26.10.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.9</td>
                            <td>1.21.130</td>
                            <td>1.3.13</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.9.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.7</td>
                            <td>1.21.120 / 124</td>
                            <td>1.3.12</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.7.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.6</td>
                            <td>1.21.110</td>
                            <td>1.3.11</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.6.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.5</td>
                            <td>1.21.100</td>
                            <td>1.3.10</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.5.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.4</td>
                            <td>1.21.90</td>
                            <td>1.3.9</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.4.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.3</td>
                            <td>1.21.80</td>
                            <td>1.3.8</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.3.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.2</td>
                            <td>1.21.70</td>
                            <td>1.3.7</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.2.zip">下载</a></td>
                        </tr>
                        <tr>
                            
                            <td>1.1</td>
                            <td>1.21.60</td>
                            <td>1.3.6</td>
                            <td><a class="download"
                                    href="https://pan.qxymc.top/download/CustomMap_for_levilamina1.1.zip">下载</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="glass">
            <div class="tab-group">
                <button class="tab-btn active" onclick="switchTab('api-doc', this)">API 接口参考</button>
                <button class="tab-btn" onclick="switchTab('tools', this)">开发辅助工具</button>
            </div>

            <div id="api-doc" class="tab-content">
                <div class="api-block">
                    <h3><span class="api-name">addMap</span> <small style="color: #666;">(Filepath, Alpha)</small></h3>
                    <p>通过本地 BIN 文件路径创建地图。这是最常用的高效导入方式。</p>
                    <div class="code-container">
                        <div class="code-header">C++ Signature <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-cpp">long long addMap(std::string path, bool useAlpha = true);</code></pre>
                    </div>
                    <div class="code-container">
                        <div class="code-header">JavaScript (LeviLamina) <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-javascript">const addMap = ll.import("CustomMap", "addMap");
let uuid = addMap("./test.bin");
log(`导入地图,UUID: ${uuid}`);</code></pre>
                    </div>
                </div>

                <div class="api-block">
                    <h3><span class="api-name">addMapNoAlpha</span> <small style="color: #666;">(Filepath)</small></h3>
                    <p>创建不带 Alpha 通道的地图，性能更高，适合不透明图像。</p>
                    <div class="code-container">
                        <div class="code-header">C++ Signature <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-cpp">long long addMapNoAlpha(std::string path);</code></pre>
                    </div>
                    <div class="code-container">
                        <div class="code-header">JavaScript (LeviLamina) <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-javascript">const addMapNoAlpha = ll.import("CustomMap", "addMapNoAlpha");
let uuid = addMapNoAlpha("plugins/MyMap/data/test_no_alpha.bin");</code></pre>
                    </div>
                </div>

                <div class="api-block">
                    <h3><span class="api-name">setMap</span> <small style="color: #666;">(Filepath, MapId,
                            Alpha)</small></h3>
                    <p>修改指定mapid的地图画数据⚠️ 调用后必须发送方块更新包才能刷新客户端显示。</p>
                    <div class="code-container">
                        <div class="code-header">C++ Signature <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-cpp">long long setMap(std::string path, int mapId, bool alpha = true);</code></pre>
                    </div>
                    <div class="code-container">
                        <div class="code-header">JavaScript (LeviLamina) <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-javascript">const setMap = ll.import("CustomMap", "setMap");
// 更新地图 ID 为 12345 的像素
setMap("plugins/MyMap/data/update.bin", 12345, true);</code></pre>
                    </div>
                </div>

                <div class="api-block">
                    <h3><span class="api-name">delMap</span> <small style="color: #666;">(UUID)</small></h3>
                    <p>删除指定 UUID 的地图数据，释放服务器内存。</p>
                    <div class="code-container">
                        <div class="code-header">C++ Signature <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-cpp">bool delMap(long long uuid);</code></pre>
                    </div>
                    <div class="code-container">
                        <div class="code-header">JavaScript (LeviLamina) <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-javascript">const delMap = ll.import("CustomMap", "delMap");
const success = delMap(12345);
if (success) log("地图删除成功");</code></pre>
                    </div>
                </div>

                <div class="api-block">
                    <h3><span class="api-name">getMapList</span> <small style="color: #666;">()</small></h3>
                    <p>返回服务器内存中加载的所有 CustomMap UUID 数组。</p>
                    <div class="code-container">
                        <div class="code-header">C++ Signature <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-cpp">std::vector&lt;long long&gt; getMapList();</code></pre>
                    </div>
                    <div class="code-container">
                        <div class="code-header">JavaScript (LeviLamina) <button class="copy-btn"
                                onclick="copyText(this)">Copy</button></div>
                        <pre><code class="language-javascript">const getMapList = ll.import("CustomMap", "getMapList");
const list = getMapList();
log(`当前世界共有 ${list.length} 张地图`);
list.forEach(uuid => log(`地图 UUID: ${uuid}`));</code></pre>
                    </div>
                </div>
            </div>

            <div id="tools" class="tab-content" style="display:none;">
                <h2>Python 自动化转换脚本</h2>
                <p>将 PNG 图片切片并转换为 CustomMap 识别的原始二进制格式（128x128 像素）。</p>
                <div class="code-container">
                    <div class="code-header">png_to_custommap.py <button class="copy-btn"
                            onclick="copyText(this)">Copy</button></div>
                    <pre><code class="language-python"># 需要安装 opencv-python
import cv2
import numpy as np
import os

def convert_png_to_bins(png_path, output_dir, tile_size=128):
    """
    将 PNG 图片转换为 Minecraft 地图 BIN 文件
    
    参数:
        png_path: 输入 PNG 文件路径
        output_dir: 输出目录
        tile_size: 每个 BIN 文件的尺寸 (默认 128x128)
    """
    # 创建输出目录
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
    
    # 读取图片
    img = cv2.imread(png_path, cv2.IMREAD_UNCHANGED)
    if img is None:
        raise ValueError(f"无法读取图片: {png_path}")
    
    # 统一为 RGBA 格式
    if len(img.shape) == 2:  # 灰度图
        img = cv2.cvtColor(img, cv2.COLOR_GRAY2RGBA)
    elif img.shape[2] == 3:  # BGR
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGBA)
    elif img.shape[2] == 4:  # BGRA
        img = cv2.cvtColor(img, cv2.COLOR_BGRA2RGBA)
    
    height, width = img.shape[:2]
    
    # 计算需要的行列数
    cols = (width + tile_size - 1) // tile_size
    rows = (height + tile_size - 1) // tile_size
    
    # 创建白色背景
    padded_height = rows * tile_size
    padded_width = cols * tile_size
    white_bg = np.zeros((padded_height, padded_width, 4), dtype=np.uint8)
    white_bg[:, :] = [255, 255, 255, 255]  # 白色不透明
    white_bg[:height, :width] = img
    
    # 分割并保存每个 tile
    for row in range(rows):
        for col in range(cols):
            # 提取 tile
            y_start = row * tile_size
            y_end = (row + 1) * tile_size
            x_start = col * tile_size
            x_end = (col + 1) * tile_size
            
            tile = white_bg[y_start:y_end, x_start:x_end]
            
            # 保存为 BIN 文件
            bin_filename = f"frame_{row}_{col}.bin"
            bin_path = os.path.join(output_dir, bin_filename)
            
            # 转换为字节并保存
            with open(bin_path, 'wb') as f:
                f.write(tile.tobytes())
            
            print(f"已生成: {bin_filename} ({tile_size}x{tile_size})")
    
    print(f"\n转换完成！共生成 {rows * cols} 个 BIN 文件")
    print(f"尺寸: {cols}列 × {rows}行")
    print(f"每个 BIN: {tile_size}x{tile_size} 像素")

if __name__ == "__main__":
    import sys
    
    if len(sys.argv) != 3:
        print("用法: python png_to_bin.py <input.png> <output_dir>")
        sys.exit(1)
    
    png_path = sys.argv[1]
    output_dir = sys.argv[2]
    
    try:
        convert_png_to_bins(png_path, output_dir)
    except Exception as e:
        print(f"错误: {e}")
        sys.exit(1)</code></pre>
                </div>

                <h2 style="margin-top: 2rem;">JavaScript 完整调用示例</h2>
                <p>包含方块更新包的完整地图更新流程。</p>
                <div class="code-container">
                    <div class="code-header">updateMap.js <button class="copy-btn"
                            onclick="copyText(this)">Copy</button></div>
                    <pre><code class="language-javascript">// 导入所有 CustomMap API
const addMap = ll.import("CustomMap", "addMap");
const addMapNoAlpha = ll.import("CustomMap", "addMapNoAlpha");
const setMap = ll.import("CustomMap", "setMap");
const delMap = ll.import("CustomMap", "delMap");
const getMapList = ll.import("CustomMap", "getMapList");

// 发送方块更新数据包（必须）
function sendBlockEntityData(x, y, z, dim, playerName) {
    const block = mc.getBlock(x, y, z, dim);
    if (!block) return;
    
    const bs = new BinaryStream();
    bs.writeBlockPos(block.pos);
    bs.writeCompoundTag(block.getBlockEntity().getNbt());
    
    const player = mc.getPlayer(playerName);
    if (player) {
        player.sendPacket(bs.createPacket(56)); // 56 = BlockEntityData
    }
}

// 更新地图函数
function updateMap(path, x, y, z, dim, player) {
    if (!File.exists(path)) return false;
    
    const m = path.match(/frame_(\d+)_(\d+)\.bin/);
    if (!m) return false;
    
    const row = parseInt(m[1]);
    const col = parseInt(m[2]);
    const mapId = 100 + row * 10 + col;
    
    // 设置像素
    setMap(path, mapId, true);
    
    // ✅ 强制客户端刷新
    sendBlockEntityData(
        x + col,
        y + (3 - row),
        z,
        dim,
        player
    );
    
    return true;
}

// 使用示例
log("CustomMap API 示例启动...");
const maps = getMapList();
log(`当前地图总数: ${maps.length}`);</code></pre>
                </div>
            </div>
        </div>

        <footer>
            <p>本页码由由ye111566制作</p>
            <p>qxymc.top 提供网站服务</p>
        </footer>

    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
    <script>
        hljs.highlightAll();

        function switchTab(id, btn) {
            document.querySelectorAll('.tab-content').forEach(el => el.style.display = 'none');
            document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
            document.getElementById(id).style.display = 'block';
            btn.classList.add('active');
        }

        function copyText(btn) {
            const code = btn.parentElement.nextElementSibling.innerText;
            navigator.clipboard.writeText(code).then(() => {
                const old = btn.innerText;
                btn.innerText = "SUCCESS!";
                btn.style.color = "#00ff00";
                setTimeout(() => {
                    btn.innerText = old;
                    btn.style.color = "#fff";
                }, 1500);
            });
        }
    </script>
</body>

</html>