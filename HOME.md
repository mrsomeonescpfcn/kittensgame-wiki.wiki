<!DOCTYPE HTML>
<html lang="zh_CN">
<head>
<script charset="utf-8" src="https://hmcdn.baidu.com/static/tongji/plugins/UrlChangeTracker.js"></script><script src="https://hm.baidu.com/hm.js?a411c4d1664dd70048ee98afe7b28f0b"></script><script src="https://hm.baidu.com/hm.js?5ebe572e50425975e9bb5543706f62e6"></script><script>
	var _hmt = _hmt || [];
	(function() {
	  var hm = document.createElement("script");
	  hm.src = "https://hm.baidu.com/hm.js?5ebe572e50425975e9bb5543706f62e6";
	  var s = document.getElementsByTagName("script")[0];
	  s.parentNode.insertBefore(hm, s);
	})();
	</script>
	
		<meta charset="utf-8">
		<meta http-equiv="Cache-Control" content="private, no-cache, no-store">

		<meta name="viewport" content="width=device-width, initial-scale=1.0">

		<script>
			if (window.location.pathname && window.location.pathname.indexOf('//') == -1) {
				if (typeof navigator.serviceWorker !== 'undefined') {
					navigator.serviceWorker.register('serviceWorker.js');
				}
			}
		</script>

		<link rel="shortcut icon" href="res/favicon.gif" type="image/x-icon">

		<!-- I only use jquery ironically -->

		<!-- <script src="lib/react.min.js"></script> -->
		<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-y/react/0.14.10/react.min.js"></script>

		<!-- Local versions of libs will be hosted so our Chinese players wont be forced to use VPN -->
		<!-- <script src="lib/jQuery.js?v=_2"></script> -->
		<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-y/jquery/3.6.0/jquery.min.js"></script>

		<!-- <script src="lib/dojo.xd.js"></script> -->
		<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-y/dojo/1.6.0/dojo.xd.js"></script>
		<!-- <script src="lib/lz-string.js"></script> -->
		<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-y/lz-string/1.4.1/lz-string.js"></script>
		<!-- <script src="lib/dropbox_v2.js"></script> -->
		<!-- <script src="lib/md5.js"></script> -->

		<!-- friends don't let friends use AMD and require.js -->
		<!-- <script src="lib/system.js?v=_2"></script> -->
		<script src="https://lf3-cdn-tos.bytecdntp.com/cdn/expire-1-y/systemjs/0.21.6/system.js"></script>
		<script>
			if (typeof React === 'undefined') {
				document.write(decodeURI('%3Cscript%20src=%22lib/react.min.js%22%3E%3C/script%3E'));
			}
			if (typeof jQuery === 'undefined') {
					document.write(decodeURI('%3Cscript%20src=%22lib/jQuery.js%22%3E%3C/script%3E'));
				}
			if (typeof dojo === 'undefined') {
				document.write(decodeURI('%3Cscript%20src=%22lib/dojo.xd.js%22%3E%3C/script%3E'));
			}
			if (typeof LZString === 'undefined') {
				document.write(decodeURI('%3Cscript%20src=%22lib/lz-string.js%22%3E%3C/script%3E'));
			}
			if (typeof SystemJS == 'undefined') {
				document.write(decodeURI('%3Cscript%20src=%22lib/system.js%22%3E%3C/script%3E'));
			}
		</script>
		<!-- <script async src="lib/google.js"></script> -->
		<script async="" src="https://www.googletagmanager.com/gtag/js?id=G-0QBDX221PR"></script>

		<script>
			window.dataLayer = window.dataLayer || [];
			function gtag(){dataLayer.push(arguments);}
			gtag('js', new Date());

			gtag('config', 'G-0QBDX221PR');
		</script>

		<script type="text/javascript">
			var now = Date.now();
			$("<link />").attr("rel", "stylesheet").attr("type", "text/css").attr("href", "res/default.css?v=" + 2).appendTo($("head"));
		</script><link rel="stylesheet" type="text/css" href="res/default.css?v=2">

		<script>
			/**
			 * Workaround for IE9 local storage :V
			 *
			 * This fix is intended for IE in general and especially for IE9,
			 * where localStorage is defined as system variable.
			 *
			 */

			window.LCstorage = window.localStorage;
			if (document.all && !window.localStorage) {
				window.LCstorage = {};
				window.LCstorage.removeItem = function() {};
			}
		</script>

		<script type="text/javascript">

			var version = "1490";

			var buildRevision = 0;
			var ksVision = 0;

			var loadingProgress = 0,
				progressMax = 0;

			var loadingMessages = [
				"喵~",
				"喵喵~",
				"喵喵喵~",
				"喵喵喵喵~",
				"喵喵喵喵喵~",
			];

			function loadModule(module) {
				loadingProgress++;
				console.log("loading module " + module + "...");
				var progress = (loadingProgress / progressMax) * 100;
				$("#loadingProgressBar").attr("value", progress);

				var i = (Math.floor(Math.random() * loadingMessages.length));
				$("#loadingProgressInfo").html(loadingMessages[i] + "...&nbsp(" + progress.toFixed() + "%)");
				return System.import(module + ".js?rev_=" + buildRevision);
			}

			function _import(module, def) {
				if (!def) {
					return loadModule(module);
				} else {
					return def.then(function() {
						return loadModule(module);
					}).catch(function(err) {
						console.error("_import#: unable to load module:", module);
						console.trace(err);
					});
				}
			}

			function loadTheme(themeId, timestamp) {
				$("<link />")
					.attr("rel", "stylesheet")
					.attr("type", "text/css")
					.attr("href", "res/theme_" + themeId + ".css?_=" + buildRevision)
					.appendTo($("head"));
			}

			dojo.addOnLoad(function() {
				var displayedVersion = version.split('').join('.');
				if (window.location.href.indexOf("alpha") >= 0) {
					displayedVersion += "-&alpha;";
				} else if (window.location.href.indexOf("beta") >= 0) {
					displayedVersion += "-&beta;";
				}

				$("#tooltip").hide();

				SystemJS.config({
					baseURL: ''
				});

				var modules = [
					"js/resources",
					"js/calendar",
					"js/buildings",
					"js/village",
					"js/science",
					"js/workshop",
					"js/diplomacy",
					"js/religion",
					"js/achievements",


					"js/jsx/left.jsx",
					"js/jsx/mid.jsx",
					"js/jsx/toolbar.jsx",
					"js/jsx/chiral.jsx",

					//required for defining IReactAware, will be relied upon by js/space
					"js/ui",

					"js/space",
					"js/prestige",
					"js/time",
					"js/stats",
					"js/challenges",
					"js/void",
					"js/math",
					"game",

					"js/toolbar"
				];
				progressMax = modules.length + 3;
				console.log("Loading...");

				//------ preload theme id ---------
				var loadedTheme = [];
				var uiData = LCstorage["com.nuclearunicorn.kittengame.ui"];
				var uiSettings = uiData && JSON.parse(uiData);
				if (uiSettings) {
					if (uiSettings.theme) {
						$("body").addClass("scheme_" + uiSettings.theme);
						loadedTheme.push(uiSettings.theme);
					}
				}

				$("#schemeToggle").on('change', function () {
					let theme = $('#schemeToggle').val();
					if (loadedTheme.indexOf(theme) == -1) {
						loadedTheme.push(theme);
						loadTheme(theme);
					}
					gamePage.toggleScheme(theme);
				});

				var def = $.getJSON("build.version.json?=" + now).then(function(json) {
					buildRevision = json.buildRevision;
					ksVision = json.ksVision;
					loadedTheme.length > 0 && loadTheme(uiSettings.theme);
					console.log("build revison is" + buildRevision);
					$("#versionLink").html(displayedVersion + ".r" + buildRevision);
				});
				def = _import("config", def);
				def = _import("i18n", def);
				def.then(function() {
					console.log("Loading locale system");
					var langPromise = i18nLang.init(buildRevision + "2");
					langPromise.done(function() {
						loadingMessages = [
							$I("ui.loading.msg.0"),
							$I("ui.loading.msg.1"),
							$I("ui.loading.msg.2"),
							$I("ui.loading.msg.3"),
							$I("ui.loading.msg.4"),
							$I("ui.loading.msg.5"),
							$I("ui.loading.msg.6"),
							$I("ui.loading.msg.7"),
							$I("ui.loading.msg.8"),
							$I("ui.loading.msg.9"),
							$I("ui.loading.msg.10"),
							$I("ui.loading.msg.11"),
							$I("ui.loading.msg.12"),
							$I("ui.loading.msg.13"),
							$I("ui.loading.msg.14"),
							$I("ui.loading.msg.15"),
						];

						def = _import("core", def);
						def.then(function() {
							console.log("Loading game modules");
							for (var i in modules) {
								def = _import(modules[i], def);
							}
							def.then(initGame);
						});

					}).fail(function() {
						console.log("Unable to load locales");
					});
				});

			});

			function initGame() {
				console.log("About to initialize the game");
				$("#loadingContainer").hide();
				$("#game").show();

				try {
					gamePage = game = new com.nuclearunicorn.game.ui.GamePage();
					gamePage.setUI(new classes.ui.DesktopUI("gameContainerId"));

					gamePage.telemetry.version = version;
					gamePage.telemetry.buildRevision = buildRevision;
					if (window.location.href.indexOf("beta") >= 0) {
						gamePage.telemetry.buildRevision += "-b";
					}

					//--------------------------
					// var dropBoxClient = new Dropbox.Dropbox({clientId: "u6lnczzgm94nwg3"}); //the starting Dropbox object
					// game.setDropboxClient(dropBoxClient);


					gamePage.load();
					gamePage.updateKarma();

					gamePage.render(true);
					gamePage.ui.renderFilters();
					gamePage.ui.onLoad();
					gamePage.start();

					var config = new classes.KGConfig();
					if (gamePage.isEldermass()) {
						if (gamePage.resPool.get("elderBox").value == 0) {
							gamePage.resPool.get("elderBox").value++;
							gamePage.msg($I("gift.get"), "important");
						}
					} else {
						if (gamePage.resPool.get("elderBox").value > 0 && gamePage.resPool.get("elderBox").value < 1) {
							gamePage.resPool.get("elderBox").value = 1;
							gamePage.msg($I("gift.repaired"), "important");
						}
					}
					//---------------------------------


					var host = window.location.hostname;
					gamePage.isLocalhost = window.location.protocol == "file:" || host == "localhost" || host == "127.0.0.1";
					if (gamePage.isLocalhost) {
						$("#devModeButton").show();
					}
				} catch (ex) {
					if (game && game.telemetry) {
						game.telemetry.logEvent("error", ex);
					}
					console.error(ex);
					console.trace();
				}

			}



			function dev() {
				if (gamePage.isLocalhost) {
					$("#dev_boostCalendar").show();
					$("#devPanelCheats").show();

					gamePage.devMode = true;
					gamePage.render();
				}
			}

			function dev_boostCalendar() {
				gamePage.calendar.ticksPerDay = 1 / 3;
			}

			function wipe() {
				gamePage.wipe();
			}
			// we don't need no css, let the dynamic height be. be, dynamic height, be.
			function resetGameLogHeight() {
				$("#devPanel").outerHeight($("#footerLinks").position().top - $("#gameLog").offset().top);
			}
			$(resetGameLogHeight);
			$(window).resize(resetGameLogHeight);
		</script>

		<title>猫国建设者 - Kittens Game - 一款黑暗灵魂增量游戏</title>
	</head>
<body class="">
		<!--汉化零碎文本 <script src="chs/chs.js?v=3"></script> <script src="chs/chscore.js?v=3"></script> -->
		<div id="gamePageContainer">

			<div id="topBar">
				<div style="padding-left: 10px; min-width: 0px; max-width: 400px; overflow: hidden; text-overflow: ellipsis;">
					<span class="gameTitle">Kittens Game </span>
					<span style="font-size: small;">
						by <a href="http://kittensgame.com/" class="copyright" target="_blank">bloodrizer</a>
					</span>
					<!--- a Dark Souls of incremental gaming -->

					<a href="#" style="color: red">
						<!-- nothing exceptional there so far -->
					</a>

					<span id="motd">
						<!-- motd -->
					</span>

					<span style="font-size: small;">
						<a href="http://kittensgame.com/beta" title="测试版本" target="_blank">β</a>
						<a href="http://kittensgame.com/web" title="国外英文官网版本" target="_blank"><strong>ML</strong></a>
						<a href="https://petercheney.gitee.io/kitten-game-cn/" title="备用网站" target="_blank">C</a>
						<a href="https://lolitalibrary.com/maomao/" title="备用网站" target="_blank"><strong>C</strong></a>
					</span>
				</div>

				<div id="devPanel" style="display: inline-block; padding-left: 15px; font-size: 14px; height: 312.5px;">
					<div id="devPanelFPS" onclick="gamePage.restartFPSCounters()">
					</div>
					<div id="devPanelCheats" style="display:none">
						<a href="#" onclick="gamePage.science.unlockAll();">All techs</a>
						<a href="#" onclick="gamePage.workshop.unlockAll();">All upgrades</a>
						<a href="#" onclick="gamePage.resPool.maxAll();">All resources</a>
						<a href="#" onclick="gamePage.bld.devAddStorage();">More storage</a>
						<a href="#" onclick="gamePage.unlockedSchemes = gamePage.ui.allSchemes; gamePage.ui.updateOptions();">All themes</a>
					</div>
				</div>

				<div id="headerLinks">
					<div id="headerToolbar" style="font-size: 12px; padding-top: 3px;"><div class="icons-container" data-reactid=".2"><noscript data-reactid=".2.0"></noscript><noscript data-reactid=".2.1"></noscript><noscript data-reactid=".2.2"></noscript><noscript data-reactid=".2.3"></noscript><noscript data-reactid=".2.4"></noscript><div class="toolbarIcon freshMessage" data-reactid=".2.5"><div data-reactid=".2.5.0">&nbsp;消息&nbsp;</div></div><div class="toolbarIcon undefined" data-reactid=".2.6"><div data-reactid=".2.6.0"><span class="kgnet-login-link status-indicator-offline" data-reactid=".2.6.0.0">* &gt;云存档&lt;</span></div></div></div></div>
					<span id="autosaveTooltip" style="padding-right: 15px; font-size: 12px; opacity: 0;">自动保存...</span>
					<span id="saveTooltip" style="padding-right: 15px; font-size: 12px; opacity: 0;">已保存!</span>
				</div>

				<div class="links-block" style="padding-top:3px; display:inline-flex;">
					<a id="save-link" href="#" onclick="gamePage.saveUI();" title="本地保存在浏览器缓存里">保存</a> |
					<a id="options-link" href="#" onclick="$('#optionsDiv').toggle();">选项</a> |

					<a id="reset-link" href="#" onclick="gamePage.reset();">重置</a> |
					<span id="devModeButton" style="display: none;"><a href="#" id="devBtn" onclick="dev();">DEV</a> |</span>
					<a id="wipe-link" href="#" onclick="wipe();">删档</a> |
					<a id="getTheApp-link" href="#" onclick="gamePage.ui.displayAppDialog();" style="font-weight: bold; color:#666;">APP</a> |
					<a href="changelog.html" target="_blank">Ver <span id="versionLink">1.4.9.0.r800</span></a>
					<a href="#" id="newVersion" onclick="gamePage.reload();" title="有新版本 !" style="display:none">↻</a>
				</div>
			</div>

			<div id="loadingContainer" style="display: none;">
				<div class="content">
					<span style="font-size:18px;"><img class="loader" width="16" height="16" src="res/ajax-loader.gif" alt="加载中">&nbsp;加载中...<br></span>
					<br>
					<progress id="loadingProgressBar" value="100" max="100"></progress>
					<div id="loadingProgressInfo">正在重启蒸汽机...&nbsp;(100%)</div>
				</div>
			</div>

			<div id="game" style="">
				

				<!-- LEFT -->
				<div id="leftColumn" class="column" style="vertical-align: top;">
					<div id="leftColumnViewport"><div data-reactid=".0"><div data-reactid=".0.0"><div data-reactid=".0.0.0"><div class="res-toolbar left" data-reactid=".0.0.0.0"><a class="link collapse" data-reactid=".0.0.0.0.0">v</a></div><div class="res-toolbar right" data-reactid=".0.0.0.1"><a class="link" data-reactid=".0.0.0.1.0">⚙</a><div class="tooltip-block" data-reactid=".0.0.0.1.1"><span data-reactid=".0.0.0.1.1.0">?</span></div></div></div><div data-reactid=".0.0.1"><div class="res-table" data-reactid=".0.0.1.1"><div class="res-row resource_catnip" data-reactid=".0.0.1.1.0"><div class="res-cell resource-name" title="猫薄荷" data-reactid=".0.0.1.1.0.1">猫薄荷</div><div class="res-cell resAmount" data-reactid=".0.0.1.1.0.2">54.63</div><div class="res-cell maxRes" data-reactid=".0.0.1.1.0.3">/5000</div><div class="res-cell resPerTick" data-reactid=".0.0.1.1.0.4">+0.94/秒</div><div class="res-cell positive-weather" data-reactid=".0.0.1.1.0.5">[+50%]</div></div><noscript data-reactid=".0.0.1.1.1"></noscript><noscript data-reactid=".0.0.1.1.2"></noscript><noscript data-reactid=".0.0.1.1.3"></noscript><noscript data-reactid=".0.0.1.1.4"></noscript><noscript data-reactid=".0.0.1.1.5"></noscript><noscript data-reactid=".0.0.1.1.6"></noscript><noscript data-reactid=".0.0.1.1.7"></noscript><noscript data-reactid=".0.0.1.1.8"></noscript><noscript data-reactid=".0.0.1.1.9"></noscript><noscript data-reactid=".0.0.1.1.a"></noscript><noscript data-reactid=".0.0.1.1.b"></noscript><noscript data-reactid=".0.0.1.1.c"></noscript><noscript data-reactid=".0.0.1.1.d"></noscript><noscript data-reactid=".0.0.1.1.e"></noscript><noscript data-reactid=".0.0.1.1.f"></noscript><noscript data-reactid=".0.0.1.1.g"></noscript><noscript data-reactid=".0.0.1.1.h"></noscript><noscript data-reactid=".0.0.1.1.i"></noscript><noscript data-reactid=".0.0.1.1.j"></noscript><noscript data-reactid=".0.0.1.1.k"></noscript><noscript data-reactid=".0.0.1.1.l"></noscript><noscript data-reactid=".0.0.1.1.m"></noscript><noscript data-reactid=".0.0.1.1.n"></noscript><noscript data-reactid=".0.0.1.1.o"></noscript><noscript data-reactid=".0.0.1.1.p"></noscript><noscript data-reactid=".0.0.1.1.q"></noscript><noscript data-reactid=".0.0.1.1.r"></noscript><noscript data-reactid=".0.0.1.1.s"></noscript><noscript data-reactid=".0.0.1.1.t"></noscript><noscript data-reactid=".0.0.1.1.u"></noscript><noscript data-reactid=".0.0.1.1.v"></noscript><noscript data-reactid=".0.0.1.1.w"></noscript><noscript data-reactid=".0.0.1.1.x"></noscript><noscript data-reactid=".0.0.1.1.y"></noscript><noscript data-reactid=".0.0.1.1.z"></noscript><noscript data-reactid=".0.0.1.1.10"></noscript><noscript data-reactid=".0.0.1.1.11"></noscript><noscript data-reactid=".0.0.1.1.12"></noscript><noscript data-reactid=".0.0.1.1.13"></noscript><noscript data-reactid=".0.0.1.1.14"></noscript><noscript data-reactid=".0.0.1.1.15"></noscript><noscript data-reactid=".0.0.1.1.16"></noscript><noscript data-reactid=".0.0.1.1.17"></noscript><noscript data-reactid=".0.0.1.1.18"></noscript><noscript data-reactid=".0.0.1.1.19"></noscript><noscript data-reactid=".0.0.1.1.1a"></noscript><noscript data-reactid=".0.0.1.1.1b"></noscript><noscript data-reactid=".0.0.1.1.1c"></noscript><noscript data-reactid=".0.0.1.1.1d"></noscript><noscript data-reactid=".0.0.1.1.1e"></noscript><noscript data-reactid=".0.0.1.1.1f"></noscript><noscript data-reactid=".0.0.1.1.1g"></noscript><noscript data-reactid=".0.0.1.1.1h"></noscript><noscript data-reactid=".0.0.1.1.1i"></noscript><noscript data-reactid=".0.0.1.1.1j"></noscript><noscript data-reactid=".0.0.1.1.1k"></noscript><noscript data-reactid=".0.0.1.1.1l"></noscript><noscript data-reactid=".0.0.1.1.1m"></noscript><noscript data-reactid=".0.0.1.1.1n"></noscript><noscript data-reactid=".0.0.1.1.1o"></noscript></div></div></div><div id="advisorsContainer" style="padding-top:10px;display:none;" data-reactid=".0.1">食品顾问:你的猫薄荷储量过低!</div><div id="fastHuntContainer" class="pin-link" style="display:none;" data-reactid=".0.2"><a href="#" data-reactid=".0.2.0"><span data-reactid=".0.2.0.0">派出猎人 (</span><span id="fastHuntContainerCount" data-reactid=".0.2.0.1"><span data-reactid=".0.2.0.1.0">0</span><span data-reactid=".0.2.0.1.1"> </span><span data-reactid=".0.2.0.1.2">次</span></span><span data-reactid=".0.2.0.2">)</span></a></div><div id="fastPraiseContainer" class="pin-link" style="visibility:hidden;" data-reactid=".0.3"><a href="#" data-reactid=".0.3.0">赞美太阳!</a></div><div data-reactid=".0.4"><div data-reactid=".0.4.0"><div class="left" data-reactid=".0.4.0.0"><a class="link collapse" data-reactid=".0.4.0.0.0">v</a></div></div></div><noscript data-reactid=".0.5"></noscript></div></div>
				</div>

				<!-- MID -->
				<div id="midColumn" style="vertical-align: top;" class="column">
					<div id="midColumnViewport" style="float:right; padding: 5px;"><div class="tooltip-block" data-reactid=".1"><span data-reactid=".1.0">?</span></div></div>
					<div id="gameContainerId" style="border: 1px solid gray;"><div class="tabsContainer"><a href="#" class="tab Bonfire activeTab" style="white-space: nowrap;">营火</a><span> | </span><a href="#" class="tab Nummon" style="white-space: nowrap;">概览</a></div><div class="tabInner Bonfire"><div class="bldTopContainer"><a href="#" class="activeTab" style="white-space: nowrap;">全部</a><span> · </span><a href="#" class="" style="white-space: nowrap;">可建造</a><span> · </span><a href="#" class="" style="white-space: nowrap;">可使用</a><span> · </span><a href="#" class="" style="white-space: nowrap;">可切换</a><span> · </span><a href="#" class="" style="white-space: nowrap;">食物生产</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">猫口</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">科学</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">储藏</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">资源</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">工业</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">文化</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">其他</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">超级建筑</a><span style="display: none;"> · </span><a href="#" class="" style="display: none; white-space: nowrap;">斑马</a><div class="bldGroupContainer"><table cellpadding="0" cellspacing="0" style="width: 100%;"><tr><td style="vertical-align: top;"><div class="btn nosel modern" style="position: relative; display: block; margin-left: auto; margin-right: auto;"><div class="btnContent" title=""><span class="btnTitle">采集猫薄荷</span></div></div><div class="btn nosel modern hasSellLink" style="position: relative; display: block; margin-left: auto; margin-right: auto;"><div class="btnContent" title=""><span class="btnTitle">猫薄荷田 (1)</span><a href="#" class="" style="padding-left: 2px; float: right; cursor: pointer;">出售</a></div></div></td><td style="vertical-align: top;"><div class="btn nosel disabled modern" style="position: relative; display: block; margin-left: auto; margin-right: auto;"><div class="btnContent" title=""><span class="btnTitle">精炼猫薄荷</span><a href="#" class="" style="padding-left: 2px; float: right; cursor: pointer; display: none;">x100</a></div></div></td></tr></table></div></div></div></div>
				</div>

				<!-- RIGHT -->
				<div id="rightColumn" class="column">
					<div>
						<span id="calendarSign" style="cursor:pointer;"></span><span id="calendarDiv" style="cursor:pointer;">春</span>
						<a id="dev_boostCalendar" href="#" onclick="dev_boostCalendar();" style="display: none; text-decoration: none; position: relative; left: 5px;">&gt;&gt;&gt;</a>
					</div>
					<div class="right-tab-header">
						<a id="logLink" href="#" class="active" onclick="gamePage.ui.hideChat();">日志</a>
						<a id="chatLink" class="chatLink" href="//shang.qq.com/wpa/qunwpa?idkey=2b9f0b27b1aabbce582429184ec05344fa384f59bf410f44071f42b271866338" target="_blank" title="点击加入猫薄荷同好会QQ群：499256691（答案：猫国建设者）">聊天</a>
					</div>
					<div id="observeButton"></div>
					<div class="right-tab" id="rightTabLog">
						<div>
							<div class="console-intro" style="padding-top: 10px; border-top: 1px solid gray;">你是猫薄荷森林中的一只小猫</div>

							<span id="clearLog">
								<a id="clearLogHref" href="#" onclick="gamePage.clearLog();">清空日志</a>
							</span>
							<span id="logFiltersBlock" style="padding-top: 5px; display: none;">
								<a id="logFiltersBlockText" onclick="gamePage.toggleFilters();" href="#">[<span id="filterIcon">+</span>] 日志过滤</a>
							</span>
							<a id="pauseBtn" style="font-size: 12px;" href="#" title="暂停/恢复游戏" onclick="gamePage.togglePause();">暂停</a>
							<a id="undoBtn" style="font-size: 12px; display: none;" href="#" title="撤销操作" onclick="gamePage.undo();">撤销（0秒）</a>

							<div id="logFilters" style="display:none"></div>
						</div>
						<div id="gameLog" style="overflow-y: scroll; padding-top: 10px; height: 100%; min-height:100%;">
							<!-- Log goes there -->
						</div>
					</div>
				</div>
				<div id="toggleCenter" onclick="gamePage.ui.toggleCenter();" class="column" tooltip="Toggle centered view">
					<span class="toggleCenter">&gt;</span>
				</div>
			<div id="tooltip" class="button_tooltip" style="top: 129.5px; left: 572px; display: none;"><div class="tooltip-inner"><div class="desc" style="padding-bottom: 8px;">在森林中采些猫薄荷</div></div></div></div>

			<div id="creditsDiv" style="display: none" class="dialog credits">
				<a id="dialogClose" class="close" href="#" onclick="$('#creditsDiv').hide();" style="position: absolute; top: 10px; right: 15px;">关闭</a>

				CSS themes: shrx, Kida, Volkeyrn (see top bar of each theme).<br>
				<br> Code contributions:
				<ul>
					<li>
						<a href="http://www.reddit.com/user/Zusias" target="_blank">Zusias</a>
					</li>
					<li>Duke</li>
					<li title="For years of dedication and support">
						<a href="http://www.reddit.com/user/xranti" target="_blank">xranti</a>
					</li>
					<li>
						<a href="http://www.reddit.com/user/klusark" target="_blank">klusark</a>
					</li>
					<li title="For save editor, inspiration and years of dedication and support">
						<a href="https://coderpatsy.bitbucket.io/" target="_blank">coderpatsy</a>
					</li>
					<li>ArcanisCz</li>
					<li>Kida</li>
					<li title="For years of dedication and support">
						freeroot
					</li>
					<li title="For years of dedication and support">
						Ethaniel
					</li>
					<li title="Alpha branch, challenges, years of contribution">
						Kyogre
					</li>
					<li title="For years of managing IRC and the wiki">
						wikimon
					</li>
					<li title="Policies design and being a Grand Mufti">
						Hunter
					</li>
					<li title="Policies, general code stuff">
						Ziggurat
					</li>
					<li title="Exploration, general code stuff">
						plcp_
					</li>
					<li title="Themes implementation">
						Volkeyrn
					</li>
					<li title="help with i18n and localization">
						<a href="http://www.reddit.com/user/Pellax">PellaAndroid</a>
					</li>
				</ul>

				Thanks a lot to 4chan/igg for being such a nice guys.<br> Thanks a lot to /r/kittensgame community for all the feedback
				and testing.<br> Special thanks to Kittens Game discord mods and members<br> Special thanks for anyone who is not
				in the list, we still love you &lt;3<br> tumblr icon by
				<a href="https://moonlight-pendent13.deviantart.com">Moonlight-pendent13</a><br>
				<br> Warmest thanks to
				<a href="http://www.reddit.com/user/ainil" target="_blank">ainil</a> for the long months of support and feedback during the formative days of KG.<br>
				<br> Thanks to mothloveslamp for supporting me and keeping me sane in my darkest hours.<br>
				<br> And finally, my undying gratitude to Waraiko.
				<br>
				<br>

			</div>


			<div id="optionsDiv" style="display: none;" class="dialog help">
				<a id="optionsDialogClose" href="#" class="close" onclick="gamePage.closeOptions()" style="position: absolute; top: 10px; right: 15px;">关闭</a>

				<label id="optionLanguage" for="languageSelector">语言:</label>
				<select id="languageSelector" onchange="gamePage.ui.updateLanguage()"><option value="en">English</option><option value="ru">Русский</option><option value="ja">日本語</option><option value="br">Português</option><option value="es">Español</option><option value="fr">Français</option><option value="cz">Čeština</option><option value="zh">中文</option><option value="zht">漢語</option><option value="pl">Polski</option><option value="de">Deutsch</option></select> &nbsp;
				<a id="addTranslationLink" target="_blank" href="https://crowdin.com/project/kittensgame" style="font-size:14px;">添加翻译</a>
				<a id="languageApplyLink" href="#" onclick="gamePage.ui.applyLanguage()" style="display: none; padding-left: 15px;">应用更改</a>
				<br>
				<br>

				<label id="optionNotation" for="notationSelector">计数制:</label>
				<select id="notationSelector" onchange="gamePage.ui.updateNotation()"><option value="si">国际单位制</option><option value="e">科学计数法</option><option value="sie">混合</option></select>
				<br>
				<br>

				<label id="optionScheme" for="schemeToggle">主题：</label>
				<select id="schemeToggle"><option value="default">经典</option><option value="dark">反转</option><option value="grassy">草绿</option><option value="sleek">整洁</option><option value="black">黑色</option><option value="wood">木质</option><option value="bluish">黛青</option><option value="grayish">灰色</option><option value="greenish">青色</option><option value="tombstone">墓碑</option><option value="spooky">诡异</option><option value="gold" disabled="disabled">&nbsp;&nbsp;土豪金</option><option value="space" disabled="disabled">&nbsp;&nbsp;太空</option><option value="school" disabled="disabled">&nbsp;&nbsp;黑板</option><option value="fluid" disabled="disabled">&nbsp;&nbsp;流体</option><option value="vessel" disabled="disabled">&nbsp;&nbsp;太空船</option><option value="minimalist" disabled="disabled">&nbsp;&nbsp;极简</option><option value="oil" disabled="disabled">&nbsp;&nbsp;石油</option><option value="unicorn" disabled="disabled">&nbsp;&nbsp;独角兽</option><option value="anthracite" disabled="disabled">&nbsp;&nbsp;黑曜石</option><option value="chocolate" disabled="disabled">&nbsp;&nbsp;巧克力</option><option value="vintage" disabled="disabled">&nbsp;&nbsp;古典</option><option value="computer" disabled="disabled">&nbsp;&nbsp;计算机</option><option value="arctic" disabled="disabled">&nbsp;&nbsp;北极</option><option value="cyber" disabled="disabled">&nbsp;&nbsp;赛博</option><option value="factory" disabled="disabled">&nbsp;&nbsp;工厂</option><option value="catnip" disabled="disabled">&nbsp;&nbsp;猫薄荷</option><option value="dune" disabled="disabled">&nbsp;&nbsp;沙丘</option></select> &nbsp;
				<a id="schemeRelock" href="#" onclick="gamePage.ui.relockSchemes()" style="font-size:14px;">重新锁定主题</a>
				<br><em><span id="schemeTip" style="font-size: 70%;">主题可以通过特定操作解锁</span></em>
				<br>
				<br>

				<input id="workersToggle" type="checkbox" onclick="gamePage.useWorkers = $('#workersToggle')[0].checked;">
				<label id="optionWorkers" for="workersToggle">启用 web worker
<i>（游戏可以在后台运行，可能会影响性能）<br>您需要保存后刷新页面使该设置生效</i></label>
				<br>

				<!-- ===================================== NOTE: FOR FULL I18N SUPPORT ===================================== -->
				<!-- add new option text into en.json and code for i18n in ui.js:classes.ui.DesktopUI.updateIndexHTMLLanguage -->

				<input id="forceHighPrecision" type="checkbox" onclick="gamePage.opts.forceHighPrecision = $('#forceHighPrecision')[0].checked;">
				<label id="optionForceHighPrecision" for="forceHighPrecision">高精度资源值</label>
				<br>

				<input id="usePerSecondValues" type="checkbox" onclick="gamePage.opts.usePerSecondValues = $('#usePerSecondValues')[0].checked;">
				<label id="optionUsePerSecondValues" for="usePerSecondValues">按秒显示资源变化 <i>（否则按tick显示资源变化）</i></label>
				<br>
				<input id="usePercentageResourceValues" type="checkbox" onclick="gamePage.opts.usePercentageResourceValues = $('#usePercentageResourceValues')[0].checked;">
				<label id="optionUsePercentageResourceValues" for="usePercentageResourceValues">已百分比显示资源变化</label>
				<br>
				<input id="showNonApplicableButtons" type="checkbox" onclick="gamePage.opts.showNonApplicableButtons = $('#showNonApplicableButtons')[0].checked;">
				<label id="optionShowNonApplicableButtons" for="showNonApplicableButtons">始终显示批量操作按钮</label>
				<br>
				<input id="usePercentageConsumptionValues" type="checkbox" onclick="gamePage.opts.usePercentageConsumptionValues = $('#usePercentageConsumptionValues')[0].checked;">
				<label id="optionUsePercentageConsumptionValues" for="usePercentageConsumptionValues">批量操作按钮使用百分比值</label>
				<br>
				<input id="highlightUnavailable" type="checkbox" onclick="gamePage.opts.highlightUnavailable = $('#highlightUnavailable')[0].checked;">
				<label id="optionHighlightUnavailable" for="highlightUnavailable">高亮显示受资源储量限制的建筑物</label>
				<br>
				<input id="set-ks-enable" type="checkbox">
				<label id="ks-label" for="set-ks-enable" style="color:red;">启用小猫珂学家</label><a href="https://petercheney.gitee.io/baike/?file=004-第三方工具/02-小猫科学家" target="_blank">&nbsp;&nbsp;[使用说明书]</a>
				<!-- [<a href="https://gitee.com/likexia/cbc-kitten-scientists" target="_blank" style="color:blue;text-decoration:none;" title="点击查看">教程</a>] -->
				<br>
				<input id="set-kgp-enable" type="checkbox">
				<label id="kgp-label" for="set-kgp-enable">启用资源进度条</label>
				<br>
				<input id="autoSaveReset" type="checkbox" onclick="gamePage.opts['autoSaveReset'] = $('#autoSaveReset')[0].checked;">
				<label id="optionAutoSaveReset" for="autoSaveReset">重置游戏自动备份存档<em>（需要在浏览器设置下载保存位置！）</em></label>
				<br>
				<input id="hideSell" type="checkbox" onclick="gamePage.opts.hideSell = $('#hideSell')[0].checked;">
				<label id="optionHideSell" for="hideSell">隐藏'出售'按钮</label>
				<br>
				<input id="hideDowngrade" type="checkbox" onclick="gamePage.opts.hideDowngrade = $('#hideDowngrade')[0].checked;">
				<label id="optionHideDowngrade" for="hideDowngrade">隐藏'降级'按钮</label>
				<br>
				<input id="hideBGImage" type="checkbox" onclick="gamePage.opts.hideBGImage = $('#hideBGImage')[0].checked; gamePage.ui.updateOptions();">
				<label id="optionHideBGImage" for="hideBGImage">隐藏背景图片</label>
				<br>
				<input id="tooltipsInRightColumn" type="checkbox" onclick="gamePage.opts.tooltipsInRightColumn = $('#tooltipsInRightColumn')[0].checked; gamePage.ui.updateOptions();">
				<label id="optionTooltipsInRightColumn" for="tooltipsInRightColumn">移动提示窗到右侧</label>
				<br>
				<br>

				<a id="optionMore" href="#" onclick="$('.optsExtra').toggle();">更多设置..</a>
				<!-- looks like a to niche option to occupy entire setting slot -->
				<div class="optsExtra" style="display:none;">
					<input id="noConfirm" type="checkbox" onclick="gamePage.opts.noConfirm = $('#noConfirm')[0].checked;">
					<label id="optionNoConfirm" for="noConfirm">清除所有工作或全部出售时无需确认（Shift+单击）</label>
					<br>
					<input id="IWSmelter" type="checkbox" onclick="gamePage.opts.IWSmelter = $('#IWSmelter')[0].checked;">
					<label id="optionIWSmelter" for="IWSmelter">钢铁意志模式下，铁储量高于95%时关闭熔炉</label>
					<br>
					<input id="disableTelemetry" type="checkbox" onclick="gamePage.opts.disableTelemetry = $('#disableTelemetry')[0].checked;">
					<label id="optionDisableTelemetry" for="disableTelemetry">禁用游戏遥测</label>
					<br>
					<input id="enableRedshift" type="checkbox" onclick="gamePage.opts.enableRedshift = $('#enableRedshift')[0].checked;">
					<label id="optionEnableRedshift" for="enableRedshift">启用离线进度</label>
					<br>
					<input id="disablePollution" type="checkbox" onclick="gamePage.opts.disablePollution = $('#disablePollution')[0].checked;">
					<label id="optionDisablePollution" for="disablePollution">取消污染显示</label>
					<br>
					<input id="enableRedshiftGflops" type="checkbox" onclick="gamePage.opts.enableRedshiftGflops = $('#enableRedshiftGflops')[0].checked;">
					<label id="optionEnableRedshiftGflops" for="enableRedshiftGflops">启用浮点的离线进度</label>
					<br>
					<input id="batchSize" type="number" min="1" max="9999" size="4" oninput="$('#batchSize')[0].value = gamePage.opts.batchSize = Math.max(1, Math.min(9999, $('#batchSize')[0].value));">
					<label id="optionBatchSize" for="batchSize">批处理次数（Ctrl+单击）</label>
					<br>
					<input id="forceLZ" type="checkbox" onclick="gamePage.opts.forceLZ = $('#forceLZ')[0].checked;">
					<label id="optionForceLZ" for="forceLZ" style="font-size: 75%;">始终以UTF-16压缩内存保存 <i>（实验性功能）</i></label>
					<br>
					<input id="compressSaveFile" type="checkbox" onclick="gamePage.opts.compressSaveFile = $('#compressSaveFile')[0].checked;">
					<label id="optionCompressSaveFile" for="compressSaveFile" style="font-size: 75%;">压缩导出的存档文件 <i>（实验性功能）<br>
警告：启用该选项生成的存档与旧版不兼容</i></label>
					<br>
				</div>

				<br>

				<input id="exportButton" type="button" value="导出" onclick="gamePage.saveExport();">

				<input id="importButton" type="button" value="导入" onclick="$('#importData').val(''); $('#importDiv').show();" style="margin-top: 10px;">
				<br>
			</div>

			<div id="exportDiv" style="display: none" class="dialog help">
				<h1 id="exportTo">导出至:</h1>
				<!-- <input id="exportToDropbox" type="button" onclick="gamePage.saveExportDropbox();" value="Dropbox (Beta)"> -->
				<input id="exportToSimpleFile" type="button" onclick="gamePage.saveToFile(false);" value="文件（简单文件名）">
				<input id="exportToFullFile" type="button" onclick="gamePage.saveToFile(true);" value="文件（详细文件名）">
				<a id="download-link" target="_blank" style="display: none"></a>
				<br>
				<span>注意：推荐导出txt传递，QQ和微信发送字母数字有长度限制</span>
				<br>
				<h1 id="exportToText">导出文本:</h1>
				<br>
				<textarea id="exportData" style="width: 550px; height: 220px;" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"></textarea>
				<br>
				<input id="closeButton" type="button" value="关闭" onclick="$('#exportDiv').hide();" style="margin-top: 10px;">
			</div>

			<div id="importDiv" style="display: none" class="dialog help">
				<div id="importWarning">警告! 导入存档将覆盖你的游戏数据</div>
				<input id="importFile" type="file" value="选择存档文件">
				<input id="doFileImportButton" type="button" value="使用文件导入" onclick="readText();" style="margin-top: 10px;">
				<br>
				<span>上面选择文件后点击使用文件导入，下面是粘贴存档后点击导入</span>
				<h1 id="importFromText">导入文本:</h1>
				<!-- <input id="importFromDropbox" type="button" onclick="gamePage.saveImportDropbox();" value="Dropbox (Beta)"> -->
				<br>
				<textarea id="importData" style="width: 550px; height: 220px;" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"></textarea>
				<br>
				<input id="doImportButton" type="button" value="导入" onclick="gamePage.saveImport(); $('#importDiv').hide();" style="margin-top: 10px;">
				<input id="cancelButton" type="button" value="取消" onclick="$('#importDiv').hide();" style="margin-top: 10px;">
			</div>

			<div id="appDiv" style="display: none" class="dialog help">
				<a id="appDialogClose" href="#" class="close" style="position: absolute; top: 10px; right: 15px;">关闭</a>

				<span id="appText">猫国建设者移动版已经发布！<br>存档都共通，转移推荐使用云存档，或者右上选项导出导入<br>QQ群(答案：猫国建设者)内有安卓版本分享（建议支持正版）<br>单击链接获取：（苹果18￥，安卓12￥）<br>都需翻墙，苹果国区已经下架了</span>
				<br>
				<br>
				<a id="appAndroid" target="_blank" href="https://play.google.com/store/apps/details?id=com.nuclearunicorn.kittensgame&amp;hl=en">Android</a>&nbsp;|&nbsp;
				<a id="appIOS" target="_blank" href="https://itunes.apple.com/us/app/kittens-game/id1198099725?mt=8">iOS</a>
				<br>
				<br>
				<br>
				<!--span style="font-size:12px;">(Will open in a new window)</span-->
			</div>

			<div id="registerDiv" style="display: none;" align="center" class="dialog help">
				<a id="registerDialogClose" href="#" class="close" style="position: absolute; top: 10px; right: 15px;">关闭</a>
				<div style="font-weight: bold; color:#666;">猫国建设者官方账号</div>
				<hr>
				<div id="registerError" style="display: block;color:#A00000;">&nbsp;</div>
				<div>
					<br>
					<span style="display: block;">推荐使用QQ数字邮箱<br>（可以显示QQ头像和昵称）</span>
					<span>电子邮箱:
						<br>
						<input type="email" id="registerEmail">
					</span>
					<form style="display: block;">
						<br>密码：
						<span style="font-size: 0.8em">(6-30字符)</span>
						<br>
						<input type="password" id="loginPassword" placeholder="请输入密码" autocomplete="off">
					</form>
					<br>
					<form style="display: block;">确认密码:
						<br>
						<input type="password" id="confirmPassword" placeholder="请输入密码" autocomplete="off">
						<br>
					</form>
					<br>
					<div class="btn modern" style="font-size:16px;" onclick="gamePage.server.register()">注册</div>
					<div style="color:#01A9DB;">
						<ul style="list-style:none">
							<li>因为官方网站注册有几率会被墙。</li>
							<li>这里注册可以代替官网注册账号。</li>
							<li>右上角选项能导入导出游戏存档。</li>
							<li>云存档能多端一键同步游戏存档。</li>
							<li>后续设置可能有点麻烦按需使用。</li>
							<li>国外官网上传和加载都有些延迟。</li>
						</ul>
					</div>
				</div>
			</div>

			<div id="importantGiteeDiv" style="display: none" class="dialog help">
				<a id="registerDialogClose" href="#" class="close" style="position: absolute; top: 10px; right: 15px;">关闭</a>
				<ul style="list-style:none">
				<li>由于Gitee官方通知，该网站可能随时被关闭。<br>原因是likexia，idlegame 网页占用了较多网络资源。请相互理解</li>
				<li>故请做好做备份，在游戏右上角的选项中可以 导出/导入 游戏存档。</li>
				<li>所以我暂时弄了几个备用站。（分流一下~）</li>
				<br>Cheney的Gitee备用：<a href="https://petercheney.gitee.io/kitten-game-cn/" title="备用网站" target="_blank" style="text-transform:lowercase;">https://petercheney.gitee.io/kitten-game-cn/</a>
				<br>Cheney的备用游戏(推荐~)：<a href="https://lolitalibrary.com/maomao/" title="备用网站" target="_blank" style="text-transform:lowercase;"><strong>https://lolitalibrary.com/maomao/</strong></a>
				<br>Cheney的备用百科：<a href="https://lolitalibrary.com/wiki/" title="备用网站" target="_blank" style="text-transform:lowercase;"><strong>https://lolitalibrary.com/wiki/</strong></a>
				<br>Github的备用游戏：<a href="https://cat-zh-mirror1.github.io/cat-zh/" title="备用网站" target="_blank" style="text-transform:lowercase;">https://cat-zh-mirror1.github.io/cat-zh/</a>
				</ul>
			</div>

			<div id="footerLinks" class="links-block">
				<a href="https://petercheney.gitee.io/baike/?file=%E9%A6%96%E9%A1%B5" target="_blank" title="猫国百科全书">百科</a> |
				<a class="chatLink" href="//shang.qq.com/wpa/qunwpa?idkey=2b9f0b27b1aabbce582429184ec05344fa384f59bf410f44071f42b271866338" target="_blank" title="点击加入猫薄荷同好会QQ群：499256691，答案：猫国建设者">Q群</a> |
				<a href="http://g8hh.com" target="_blank" title="更多好玩的放置游戏，就来锅巴汉化">锅巴汉化</a> |
				<!-- <a href="http://kittensgame.tumblr.com" target="_blank">tumblr</a> | -->
				<!-- <a href="#" onclick="$('#helpDiv').toggle();">help</a> | -->
				<a href="#" onclick="$('#creditsDiv').toggle();">人员</a> |
				<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&amp;business=82FJX5M8M3GVN" target="_blank">捐赠</a> |
				<a href="https://www.patreon.com/bloodrizer" target="_blank">支持</a>
				<!--  | <a href="classic/" target="_blank">classic</a> -->
			</div>
		</div>
		<!--客服 开始-->
		<link rel="stylesheet" href="chs/kf.css?v=2" type="text/css" media="screen" charset="utf-8">
		<script src="chs/kf.js?v=3"></script>
		<!--客服 结束-->

		<script type="text/javascript">
			//            科学家1.5.0
			var enableKS = function() {
				localStorage['zh.ks.enable'] = 'enable';
				$("#ks-label").text("可爱的猫猫科学家为您服务");
				$("#set-ks-enable").attr("checked", true);
				var srcScientists = "https://petercheney.gitee.io/scientists/kitten-scientists.user.js?v=";
				document.body.appendChild(document.createElement('script')).src = srcScientists + new Date().getDate() + ksVision;
			};
			var disableKS = function() {
				localStorage['zh.ks.enable'] = 'disable';
				$("#ks-label").text("小猫科学家将在页面刷新后关闭");
				$("#set-ks-enable").attr("checked", false);
			};
			
		   var ks = function() {
				if (ksVision) {
					if (localStorage['zh.ks.enable'] === 'enable') {
						enableKS();
					}
				} else {
					setTimeout(function() {
						ks();
					}, 500);
				}
			};
			ks();

			$("#set-ks-enable").on('change', function() {
				if (localStorage['zh.ks.enable'] === 'enable') {
					disableKS();
					alert("请在保存游戏后刷新页面");
				} else if (!localStorage['zh.ks.enable']) {
					alert("第一次使用珂学家请点击说明书链接并参考\n触发条件为该项目的触发资源的 当前资源 / 资源上限 达到多少时会触发珂学家的该项目\n太阳教团在附加项目里\n\n珂学家设置请根据自身实际情况调整，并不能做到满足所有人\n挂机推荐工艺项目默认设置能勾限制尽量勾限制\n文化、钛、科学爆仓属于正常现象\n还有问题或者建议，可以在猫国群找Cheney");
					enableKS();
				} else {
					enableKS();
				}
			});

			var enableKGP = function() {
				localStorage['zh.kgp.enable'] = 'enable';
				$("#kgp-label").text("资源进度条已启动");
				$("#set-kgp-enable").attr("checked", true);
				document.body.appendChild(document.createElement('script')).src = 'KGP.js?v=2';
			};
			var disableKGP = function() {
				localStorage['zh.kgp.enable'] = 'disable';
				$("#kgp-label").text("资源进度条将在页面刷新后关闭");
				$("#set-kgp-enable").attr("checked", false);
			};

			if (localStorage['zh.kgp.enable'] === 'enable') {
				enableKGP();
			}
			$("#set-kgp-enable").on('change', function() {
				if (localStorage['zh.kgp.enable'] === 'enable') {
					disableKGP();
					alert("请在保存游戏后刷新页面");
				} else {
					enableKGP();
				}
			});

			var nummonLoad = function() {
				if (typeof gamePage !== "undefined") {
					// NummonInit();
					var srcNummon = 'https://petercheney.gitee.io/nummoncalc/NummonCalc.js?v=';
					document.body.appendChild(document.createElement('script')).src = srcNummon + ksVision;
					clearInterval(numId);
					numId = nummonLoad = srcNummon = null;
				}
			};
			var numId = setInterval(nummonLoad, 2500);
		</script>

		<script type="text/javascript">
			var paragonWebsite = function() {
				if (typeof gamePage !== "undefined") {
					var b = game.prestige.getParagonStorageRatio();
					var c = game.resPool.get('timeCrystal').value;
					var d = game.religion.getTU("blackObelisk").val;
					var e = localStorage['zh.ks.enable'];
					if (b > 2.5 && c > 2.2e5 && d > 55 && e == 'enable') {
						for (var i = 0; i < 6; i++) {
							var a = '#footerLinks > a:nth-child(' + i + ')';
							a = document.querySelector(a);
							if (a && a.innerText == "捐赠") {
								a.href = 'https://petercheney.gitee.io/cheney/index.html';
								a.innerText = "自动领导力";
								a.title = "Cheney的网站需要自己导入存档哦";
								clearInterval(id);
								paragonWebsite = a = b = c = d = e = id = null;
								break;
							}
						}
					}
				}
			};
			var id = setInterval(paragonWebsite, 10000);
			//var gitee = setTimeout(() => {
			//	if (game && game.ui) {
			//		game.ui.showDialog("importantGiteeDiv");
			//	}
			//}, 5000);
		</script>
		<script type="text/javascript">
			function readText() {
				var file = document.getElementById("importFile").files[0];
				if (!file) {
					return;
				}
				var reader = new FileReader();
				reader.readAsText(file);
				reader.onload = function(data) {
					gamePage.saveImport(this.result);
				};
				$('#importDiv').hide();
				reader = null;
			}
		</script>
	

<script>
var _hmt = _hmt || [];
(function() {
  var hm = document.createElement("script");
  hm.src = "https://hm.baidu.com/hm.js?a411c4d1664dd70048ee98afe7b28f0b";
  var s = document.getElementsByTagName("script")[0]; 
  s.parentNode.insertBefore(hm, s);
})();
</script>

<script>
    window.goatcounter = {
        path: function(p) { return location.host + p }
    }
</script>
<script data-goatcounter="https://visit.oschina.net/count" async="" src="//visit.oschina.net/count.js"></script>

<!-- 客服动态内容 开始 --><div class="main-im"><div id="open_im" class="open-im">&nbsp;</div><div class="close-ball">x</div><div class="im_main" id="im_main" style="display: none;"><div id="close_im" class="close-im"><a href="javascript:void(0);" title="点击关闭">&nbsp;</a></div><a href="https://qm.qq.com/cgi-bin/qm/qr?k=tCJDY9A6mYcHFtdu13CrU8OqepUIwR-j&amp;jump_from=webapi" target="_blank" class="im-qq qq-a" title="猫国建设者交流群:499256691"><div class="qq-container"></div><div class="qq-hover-c"><img class="img-qq" src="https://p.qlogo.cn/gh/499256691/499256691/?v= 17" width="60px" height="80px"></div><span>点击加群</span></a><div class="im-tel"><div>猫国QQ群:</div><div class="tel-num">499256691</div><div>更多同类游戏:</div><div class="tel-num"><a href="http://www.gityx.com" target="_blank" title="Git游戏：gityx.com~">Git游戏</a><a href="http://g8hh.com" target="_blank" style="margin-left:5px;" title="锅巴汉化：g8hh.com">锅巴汉化</a><br><a href="http://bbs.gityx.com/" target="_blank" style="margin-left:5px;" title="点击查看游戏攻略">游戏攻略交流论坛</a></div></div><div class="im-footer" style="position:relative"><div class="weixing-container"><div class="weixing-show"><div class="weixing-txt" style="font-size:13px;">打开微信扫一扫<br>关注公众号<br><br><a href="http://shang.qq.com/wpa/qunwpa?idkey=d10d784492d5e73cca25ff48f4763bdc14f698ffdbf42adbb0e9304495cb0387" target="_blank" title="点击加入 - Git游戏交流群:627141737">Git游戏</a></div><img class="weixing-ma" src="https://cdn.jsdelivr.net/gh/g8hh/g8hh.github.io/static/images/kf/weixing-ma.jpg"><div class="weixing-sanjiao"></div><div class="weixing-sanjiao-big"></div></div></div><div class="go-top"><a href="javascript:;" title="返回顶部"></a> </div><div style="clear:both"></div></div></div></div><!-- 客服动态内容 结束 --><script src="https://petercheney.gitee.io/nummoncalc/NummonCalc.js?v=67"></script></body>