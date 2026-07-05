<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grok Live TV - Free US Channels</title>
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
    <script src="https://cdn.jsdelivr.net/npm/video.js@8/dist/video.min.js"></script>
    <link href="https://cdn.jsdelivr.net/npm/video.js@8/dist/video-js.min.css" rel="stylesheet">
    <style>
        body { margin: 0; font-family: Arial, sans-serif; background: #111; color: #fff; overflow: hidden; }
        .container { display: flex; height: 100vh; }
        .sidebar { width: 320px; background: #1a1a1a; overflow-y: auto; border-right: 1px solid #333; }
        .player-container { flex: 1; display: flex; flex-direction: column; }
        #video { width: 100%; height: 100%; background: #000; }
        .channel-list { list-style: none; padding: 0; margin: 0; }
        .channel-item { padding: 12px; cursor: pointer; border-bottom: 1px solid #333; display: flex; align-items: center; }
        .channel-item:hover, .channel-item.active { background: #0066cc; }
        .logo { width: 48px; height: 48px; margin-right: 12px; object-fit: contain; background: #222; padding: 2px; border-radius: 4px; }
        .search { width: 100%; padding: 15px; box-sizing: border-box; background: #222; border: none; color: #fff; font-size: 1.1em; }
        .epg { background: #1a1a1a; padding: 15px; max-height: 220px; overflow-y: auto; border-top: 1px solid #333; }
        .header { background: #000; padding: 15px; text-align: center; font-size: 1.8em; font-weight: bold; }
        .categories { padding: 10px; display: flex; gap: 8px; flex-wrap: wrap; background: #222; }
        .cat-btn { padding: 6px 14px; background: #333; border: none; color: #fff; border-radius: 999px; cursor: pointer; font-size: 0.95em; }
        .cat-btn.active { background: #0066cc; }
    </style>
</head>
<body>
    <div class="header">🚀 Grok Live TV - Free US & FAST Channels</div>
    <div class="container">
        <div class="sidebar">
            <input type="text" id="search" class="search" placeholder="🔍 Search channels...">
            <div class="categories" id="categories"></div>
            <ul class="channel-list" id="channel-list"></ul>
        </div>

        <div class="player-container">
            <video id="video" class="video-js vjs-big-play-centered" controls preload="auto" data-setup='{"liveui": true}'></video>
            <div class="epg" id="epg-panel">
                <h3>📺 Now / EPG</h3>
                <div id="current-program"></div>
                <div id="upcoming"></div>
            </div>
        </div>
    </div>

    <script>
        const playlists = [
            "https://iptv-org.github.io/iptv/countries/us.m3u",
            "https://raw.githubusercontent.com/Free-TV/IPTV/master/playlist.m3u8"
        ];

        let channels = [];
        let player;

        function initPlayer() {
            player = videojs('video', { fluid: true, liveui: true, autoplay: false });
        }

        async function loadPlaylists() {
            const listEl = document.getElementById('channel-list');
            listEl.innerHTML = '<li style="padding:15px">Loading free US channels...</li>';

            for (const url of playlists) {
                try {
                    const res = await fetch(url);
                    const text = await res.text();
                    parseM3U(text);
                } catch(e) {}
            }
            renderChannels();
            populateCategories();
        }

        function parseM3U(data) {
            const lines = data.split('\n');
            let ch = null;
            for (let line of lines) {
                line = line.trim();
                if (line.startsWith('#EXTINF:')) {
                    ch = {};
                    const name = line.match(/,(.+)$/);
                    if (name) ch.name = name[1].trim();
                    const logo = line.match(/tvg-logo="([^"]*)"/);
                    if (logo) ch.logo = logo[1];
                    const group = line.match(/group-title="([^"]*)"/);
                    if (group) ch.group = group[1];
                } else if (line && !line.startsWith('#') && ch) {
                    ch.url = line;
                    channels.push(ch);
                    ch = null;
                }
            }
        }

        function renderChannels(filtered = channels) {
            const ul = document.getElementById('channel-list');
            ul.innerHTML = '';
            filtered.forEach((ch, i) => {
                const li = document.createElement('li');
                li.className = 'channel-item';
                li.innerHTML = `\( {ch.logo ? `<img src=" \){ch.logo}" class="logo" onerror="this.style.display='none'">` : ''}<span>${ch.name}</span>`;
                li.onclick = () => {
                    document.querySelectorAll('.channel-item').forEach(el => el.classList.remove('active'));
                    li.classList.add('active');
                    playChannel(ch);
                };
                ul.appendChild(li);
            });
        }

        function playChannel(ch) {
            if (Hls.isSupported() && ch.url.includes('.m3u8')) {
                const hls = new Hls();
                hls.loadSource(ch.url);
                hls.attachMedia(player.tech_.el_);
            } else {
                player.src({src: ch.url, type: 'video/mp4'});
            }
            player.play();
            showEPG(ch);
        }

        function showEPG(ch) {
            document.getElementById('current-program').innerHTML = `<strong>Now on ${ch.name}:</strong><br>Live Stream (Public/FAST Channel)`;
            document.getElementById('upcoming').innerHTML = `<small>Tip: For full EPG use iptv-epg.org XML with advanced players</small>`;
        }

        function populateCategories() {
            const cats = ['All', ...new Set(channels.map(c => c.group || 'Uncategorized'))];
            const div = document.getElementById('categories');
            div.innerHTML = '';
            cats.forEach(cat => {
                const btn = document.createElement('button');
                btn.className = `cat-btn ${cat === 'All' ? 'active' : ''}`;
                btn.textContent = cat;
                btn.onclick = () => {
                    document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    const f = cat === 'All' ? channels : channels.filter(c => (c.group || 'Uncategorized') === cat);
                    renderChannels(f);
                };
                div.appendChild(btn);
            });
        }

        document.getElementById('search').addEventListener('input', e => {
            const term = e.target.value.toLowerCase();
            const filtered = channels.filter(ch => ch.name.toLowerCase().includes(term));
            renderChannels(filtered);
        });

        window.onload = () => {
            initPlayer();
            loadPlaylists();
        };
    </script>
</body>
</html>
