---
title: 模板下载
createTime: 2025/10/31 21:51:53
permalink: /components/template.html
---

### 基础模板

基于 uView Next 4.1 和 UniApp X 构建的跨平台应用开发模板，帮助开发者快速启动项目

<div class="cards">
    <ul class="container">   
        <li >
            <div class="card">
                <img src="/images/b4b910e7f5919defa0b936c4fe03f4d.png" alt="">
                <h3>基础模板</h3>
                <p>基础模板只包含了最基础的项目结构和基础功能，帮助开发者快速启动项目。</p>
                <a href="/resources/uview-starter.zip" download>下载</a>
            </div>
        </li>
		<li>
            <div class="card">
                <img src="/images/b4b910e7f5919defa0b936c4fe03f4d.png" alt="">
                <h3>RuoYi版</h3>
                <p>基于SpringBoot开发的若依框架的模板，只为帮助开发者快速启动项目。</p>
                <a href="/resources/uview-starter-ruoyi.zip" download >下载</a>
            </div>
        </li>
		<li>
            <div class="card">
                <img src="/images/b4b910e7f5919defa0b936c4fe03f4d.png" alt="">
                <h3>likeadmin版</h3>
                <p>基于likeadmin（PHP）通用管理后台开发的模板，帮助开发者快速启动项目。</p>
                <a href="javascript:void(0);" disabled >即将推出</a>
            </div>
        </li>
    </ul>
</div>

<style lang="scss">
	.card {
		background: #fbfcfd;
		height: 204px;
		text-align: center
	}

	.card h4 {
		font-size: 18px;
		color: #1f2d3d;
		font-weight: 400;
		margin: 0
	}

	.card span {
		font-size: 14px;
		color: #99a9bf
    }
    
    .card {
		height: 394px;
		width: 100%;
		background: #fff;
		border: 1px solid #eaeefb;
		border-radius: 5px;
		box-sizing: border-box;
		text-align: center;
		position: relative;
		transition: bottom .3s;
        bottom: 0;
        transition: box-shadow .3s;
    }
    
    .card:hover {
        box-shadow: 0 3px 5px -4px rgba(0,0,0,.12), 0 4px 12px 0 rgba(0,0,0,.08), 0 9px 24px 6px rgba(0,0,0,.05);
    }

	.card img {
		margin: 40px auto 35px;
        height: 100px;
        width: 100px
	}

	.card h3 {
		margin: 0 0 10px;
		font-size: 18px;
		color: #1f2f3d;
		font-weight: 400;
		height: 22px
	}

	.card p {
		font-size: 14px;
		color: #99a9bf;
		padding: 0 30px;
		margin: 0;
		word-break: break-all;
		line-height: 1.8
	}

	.card a {
		height: 42px;
		width: 190px;
		display: inline-block;
		line-height: 42px;
		font-size: 14px;
		background-color: #409eff;
		color: #fff;
		text-align: center;
		border: 0;
		padding: 0;
		cursor: pointer;
		border-radius: 2px;
		transition: all .3s;
		text-decoration: none;
        margin-top: 20px;
        transition: opacity 0.3s;
    }

	.card a[disabled] {
		opacity: 0.5;
		cursor: not-allowed;
	}
    
    .cards {
		margin: 0px 0 70px
	}

	.cards .container {
		padding: 0;
		width: auto
	}

	.cards .container:after,
	.cards .container:before {
		display: table;
		content: ""
	}

	.cards .container:after {
		clear: both
	}

	.cards li {
		width: 28%;
		padding: 0 19px;
		box-sizing: border-box;
		float: left;
		list-style: none;
        margin-top: 30px !important;
	}
</style>
