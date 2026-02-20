<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>DREADLIKEME • Nightline TV</title>

  <style>
    :root{
      --bg:#0b0b10;
      --text:#f3f3ff;
      --muted: rgba(243,243,255,.72);

      --twitch:#9146ff;
      --twitch2:#a970ff;

      --danger:#ff3b6b;
      --ring: rgba(145,70,255,.35);
      --line: rgba(255,255,255,.10);

      --radius: 22px;
      --shadow: 0 18px 55px rgba(0,0,0,.55);
    }

    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;
      background:
        radial-gradient(900px 400px at 10% -10%, rgba(145,70,255,.25), transparent 55%),
        radial-gradient(900px 400px at 90% 10%, rgba(169,112,255,.18), transparent 50%),
        radial-gradient(800px 500px at 50% 100%, rgba(255,59,107,.10), transparent 60%),
        var(--bg);
      color:var(--text);
      min-height:100vh;
    }

    .wrap{max-width:760px;margin:0 auto;padding:28px 16px 40px}
    .card{
      background: linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.03));
      border: 1px solid var(--line);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow:hidden;
      position:relative;
    }

    .card::before{
      content:"";
      position:absolute; inset:-2px;
      background: conic-gradient(from 180deg,
        rgba(145,70,255,.0),
        rgba(145,70,255,.55),
        rgba(255,59,107,.35),
        rgba(145,70,255,.0)
      );
      filter: blur(18px);
      opacity:.55;
      pointer-events:none;
      animation: spin 6.5s linear infinite;
    }
    .card::after{
      content:"";
      position:absolute; inset:0;
      background: rgba(12,12,18,.85);
      backdrop-filter: blur(10px);
      pointer-events:none;
    }
    @keyframes spin{to{transform:rotate(360deg)}}

    .inner{position:relative; z-index:1; padding:22px}
    .top{
      display:flex; gap:16px; align-items:center;
      padding:10px 10px 14px;
    }

    .logo{
      width:86px; height:86px;
      border-radius: 18px;
      border: 1px solid rgba(255,255,255,.12);
      background: linear-gradient(180deg, rgba(145,70,255,.25), rgba(0,0,0,.2));
      box-shadow: 0 12px 30px rgba(145,70,255,.18);
      object-fit: cover;
      flex:0 0 auto;
    }

    .brand{flex:1}
    .titleRow{display:flex; gap:10px; align-items:center; flex-wrap:wrap}
    h1{
      margin:0;
      font-size: 26px;
      letter-spacing:.2px;
      line-height:1.05;
    }
    .tagline{
      margin:6px 0 0;
      color: var(--muted);
      font-size: 14px;
    }

    .badge{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding:7px 10px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.06);
      box-shadow: 0 10px 28px rgba(0,0,0,.25);
      font-size: 12.5px;
      color: rgba(255,255,255,.92);
    }
    .dot{
      width:8px;height:8px;border-radius:99px;
      background: var(--danger);
      box-shadow: 0 0 0 4px rgba(255,59,107,.18);
      animation: pulse 1.2s ease-in-out infinite;
    }
    @keyframes pulse{50%{transform:scale(1.15); box-shadow:0 0 0 8px rgba(255,59,107,.10)}}

    .divider{
      height:1px;
      background: linear-gradient(90deg, transparent, rgba(145,70,255,.35), rgba(255,255,255,.10), transparent);
      margin: 6px 0 16px;
    }

    .grid{
      display:grid;
      grid-template-columns: 1fr;
      gap:12px;
    }

    .btn{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      text-decoration:none;
      color:var(--text);
      padding:14px 14px;
      border-radius: 16px;
      border: 1px solid rgba(255,255,255,.12);
      background: rgba(255,255,255,.06);
      transform: translateZ(0);
      transition: transform .15s ease, background .15s ease, border-color .15s ease, box-shadow .15s ease;
      position:relative;
      overflow:hidden;
    }
    .btn::before{
      content:"";
      position:absolute; inset:-2px;
      background: radial-gradient(300px 80px at 20% 20%, rgba(145,70,255,.35), transparent 60%),
                  radial-gradient(260px 90px at 80% 10%, rgba(255,59,107,.16), transparent 60%);
      opacity:.9;
      pointer-events:none;
    }
    .btn:hover{
      transform: translateY(-2px);
      background: rgba(255,255,255,.09);
      border-color: rgba(145,70,255,.35);
      box-shadow: 0 16px 38px rgba(0,0,0,.35), 0 0 0 4px var(--ring);
    }
    .btn:active{transform: translateY(0px) scale(.99)}

    .left{
      display:flex; align-items:center; gap:12px;
      position:relative; z-index:1;
      min-width:0;
    }
    .labelWrap{min-width:0}
    .label{
      font-weight: 800;
      letter-spacing:.2px;
      white-space:nowrap;
      overflow:hidden;
      text-overflow: ellipsis;
    }
    .sub{
      font-size: 12.5px;
      color: var(--muted);
      margin-top:3px;
      white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
    }
    .right{
      position:relative; z-index:1;
      display:flex; align-items:center; gap:8px;
      color: rgba(255,255,255,.80);
      font-size: 12px;
      flex:0 0 auto;
    }
    .pill{
      padding:6px 10px;
      border-radius: 999px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(0,0,0,.20);
    }

    .icon{
      width:22px;height:22px; flex:0 0 auto;
      filter: drop-shadow(0 10px 14px rgba(0,0,0,.35));
    }

    /* themed hover accents */
    .btn.twitch:hover{border-color: rgba(145,70,255,.60)}
    .btn.youtube:hover{border-color: rgba(255,0,51,.40)}
    .btn.insta:hover{border-color: rgba(221,42,123,.45)}
    .btn.discord:hover{border-color: rgba(88,101,242,.45)}
    .btn.merch:hover{border-color: rgba(46,213,115,.35)}

    .sectionTitle{
      margin: 18px 0 10px;
      font-size: 14px;
      letter-spacing:.25px;
      color: rgba(255,255,255,.86);
      display:flex; align-items:center; gap:10px;
    }
    .sectionTitle .line{
      height:1px; flex:1;
      background: linear-gradient(90deg, rgba(145,70,255,.45), rgba(255,255,255,.12), transparent);
    }

    .player{
      background: rgba(255,255,255,.04);
      border: 1px solid rgba(255,255,255,.10);
      border-radius: 18px;
      overflow:hidden;
      box-shadow: 0 12px 30px rgba(0,0,0,.35);
    }
    .playerHead{
      display:flex; justify-content:space-between; align-items:center;
      padding: 12px 12px;
      background: rgba(0,0,0,.25);
      border-bottom: 1px solid rgba(255,255,255,.08);
      color: rgba(255,255,255,.9);
      font-size: 12.5px;
    }
    .playerHead .mini{color:var(--muted)}
    iframe{display:block; width:100%; height: 360px; border:0}

    .footer{
      text-align:center;
      margin-top:16px;
      color: rgba(255,255,255,.55);
      font-size: 12px;
    }

    @media (max-width: 480px){
      .top{padding:8px 6px 10px}
      .logo{width:74px;height:74px;border-radius:16px}
      h1{font-size:23px}
      iframe{height: 280px}
    }
  </style>
</head>

<body>
  <div class="wrap">
    <div class="card">
      <div class="inner">

        <script>
          const CONFIG = {
            brandName: "DREADLIKEME TV",
            tagline: "Nightline TV • Streams • Clips • Community",

            twitchChannel: "DREADLIKEME",
            youtubeUrl: "https://www.youtube.com/channel/UCnCyCe28FZW9wwz5UTBEojw",
            instaUrl: "https://www.instagram.com/dreadlikemettv/",
            discordUrl: "https://discord.com/invite/9sYpy6SCZC",
            merchUrl: "https://dreadlikeme-shop.fourthwall.com/en-eur",

            archiveUrl: "",

            playerMode: "twitch",
            twitchParentDomain: "deinuser.github.io",  // <-- HIER später ändern (siehe Hinweis unten)

            liveMode: "manual",
            manualIsLive: true
          };
        </script>

        <div class="top">
          <img class="logo" src="logo.png" alt="Logo" />

          <div class="brand">
            <div class="titleRow">
              <h1 id="brandName">DREADLIKEME TV</h1>
              <span class="badge" id="liveBadge">
                <span class="dot"></span>
                <span id="liveText">LIVE</span>
              </span>
            </div>
            <p class="tagline" id="tagline">Nightline TV • Streams • Clips • Community</p>
          </div>
        </div>

        <div class="divider"></div>

        <div class="grid" id="links"></div>

        <div class="sectionTitle">
          <span>📺 Nightline TV</span>
          <div class="line"></div>
        </div>

        <div class="player">
          <div class="playerHead">
            <div><strong id="playerTitle">Nightline TV</strong> <span class="mini" id="playerMini">@DREADLIKEME</span></div>
            <div class="pill" id="playerPill">Twitch</div>
          </div>
          <div id="playerWrap"></div>
        </div>

        <div class="footer" id="footer">© DREADLIKEME TV</div>
      </div>
    </div>
  </div>

  <script>
    const ICONS = {
      twitch: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M4 3h18v10.5L17 19h-4l-2 2H8v-2H4V3Z" stroke="white" stroke-opacity=".9" stroke-width="1.6" />
        <path d="M8.5 7.5v5M13 7.5v5" stroke="white" stroke-opacity=".9" stroke-width="1.9" stroke-linecap="round"/>
      </svg>`,
      youtube: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M21 8.2a3 3 0 0 0-2.1-2.1C17.2 5.6 12 5.6 12 5.6s-5.2 0-6.9.5A3 3 0 0 0 3 8.2a31.6 31.6 0 0 0 0 7.6 3 3 0 0 0 2.1 2.1c1.7.5 6.9.5 6.9.5s5.2 0 6.9-.5A3 3 0 0 0 21 15.8a31.6 31.6 0 0 0 0-7.6Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M10.5 9.5 15 12l-4.5 2.5V9.5Z" fill="white" fill-opacity=".9"/>
      </svg>`,
      insta: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M7.2 3h9.6A4.2 4.2 0 0 1 21 7.2v9.6A4.2 4.2 0 0 1 16.8 21H7.2A4.2 4.2 0 0 1 3 16.8V7.2A4.2 4.2 0 0 1 7.2 3Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M12 16a4 4 0 1 0 0-8 4 4 0 0 0 0 8Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M17 7.2h.01" stroke="white" stroke-opacity=".9" stroke-width="3" stroke-linecap="round"/>
      </svg>`,
      discord: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M7.5 7.2c1.7-1.3 3.4-1.8 4.5-1.9 1.1.1 2.8.6 4.5 1.9" stroke="white" stroke-opacity=".9" stroke-width="1.6" stroke-linecap="round"/>
        <path d="M6 8.2c-.7 2.2-.8 4.4-.3 6.6 1.8 1.4 3.8 2.1 6.3 2.2 2.5-.1 4.5-.8 6.3-2.2.5-2.2.4-4.4-.3-6.6-1.8-1.1-3.6-1.7-5.7-1.8-2.1.1-3.9.7-5.7 1.8Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M9.3 13.1h.01M14.7 13.1h.01" stroke="white" stroke-opacity=".9" stroke-width="3" stroke-linecap="round"/>
      </svg>`,
      merch: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M6 7h12l-1 14H7L6 7Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M9 9V7a3 3 0 0 1 6 0v2" stroke="white" stroke-opacity=".9" stroke-width="1.6" stroke-linecap="round"/>
      </svg>`,
      archive: `<svg class="icon" viewBox="0 0 24 24" fill="none" aria-hidden="true">
        <path d="M4 7h16v14H4V7Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M8 3h8l2 4H6l2-4Z" stroke="white" stroke-opacity=".9" stroke-width="1.6"/>
        <path d="M9 12h6" stroke="white" stroke-opacity=".9" stroke-width="1.8" stroke-linecap="round"/>
      </svg>`
    };

    const $ = (id) => document.getElementById(id);

    $("brandName").textContent = CONFIG.brandName;
    $("tagline").textContent = CONFIG.tagline;
    $("footer").textContent = `© ${CONFIG.brandName}`;

    // Live Badge (manual)
    if (CONFIG.manualIsLive){
      $("liveText").textContent = "LIVE";
    } else {
      $("liveText").textContent = "OFFLINE";
      const dot = document.querySelector(".dot");
      dot.style.background = "rgba(255,255,255,.45)";
      dot.style.boxShadow = "0 0 0 4px rgba(255,255,255,.10)";
      dot.style.animation = "none";
    }

    const links = [];
    links.push({
      cls: "btn twitch",
      href: `https://twitch.tv/${CONFIG.twitchChannel}`,
      icon: ICONS.twitch,
      label: "Twitch Live",
      sub: `twitch.tv/${CONFIG.twitchChannel}`,
      right: "Go"
    });

    links.push({
      cls: "btn youtube",
      href: CONFIG.youtubeUrl,
      icon: ICONS.youtube,
      label: "YouTube",
      sub: "Videos & Highlights",
      right: "Watch"
    });

    links.push({
      cls: "btn insta",
      href: CONFIG.instaUrl,
      icon: ICONS.insta,
      label: "Instagram",
      sub: "@dreadlikemettv",
      right: "Follow"
    });

    links.push({
      cls: "btn discord",
      href: CONFIG.discordUrl,
      icon: ICONS.discord,
      label: "Discord",
      sub: "Join the community",
      right: "Join"
    });

    links.push({
      cls: "btn merch",
      href: CONFIG.merchUrl,
      icon: ICONS.merch,
      label: "Merch Shop",
      sub: "Fourthwall Store (EUR)",
      right: "Shop"
    });

    if (CONFIG.archiveUrl && CONFIG.archiveUrl.trim().length){
      links.push({
        cls: "btn",
        href: CONFIG.archiveUrl,
        icon: ICONS.archive,
        label: "Video-Archiv",
        sub: "Alle VODs & Uploads",
        right: "Open"
      });
    } else {
      links.push({
        cls: "btn",
        href: "#",
        icon: ICONS.archive,
        label: "Video-Archiv (coming soon)",
        sub: "bald online",
        right: "Soon",
        disabled: true
      });
    }

    const linksEl = $("links");
    linksEl.innerHTML = links.map(l => {
      const attrs = l.disabled
        ? `onclick="return false;" aria-disabled="true" style="opacity:.7;cursor:not-allowed;"`
        : `href="${l.href}" target="_blank" rel="noreferrer"`;
      return `
        <a class="${l.cls}" ${attrs}>
          <div class="left">
            ${l.icon}
            <div class="labelWrap">
              <div class="label">${l.label}</div>
              <div class="sub">${l.sub}</div>
            </div>
          </div>
          <div class="right">
            <span class="pill">${l.right}</span>
          </div>
        </a>
      `;
    }).join("");

    // Player (Twitch)
    const playerWrap = $("playerWrap");
    const iframe = document.createElement("iframe");
    iframe.src = `https://player.twitch.tv/?channel=${encodeURIComponent(CONFIG.twitchChannel)}&parent=${encodeURIComponent(CONFIG.twitchParentDomain)}&muted=true`;
    iframe.allow = "autoplay; fullscreen";
    iframe.allowFullscreen = true;
    playerWrap.appendChild(iframe);
  </script>
</body>
</html>
