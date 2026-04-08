<script lang="ts" setup>

import { ElIcon } from 'element-plus'
import { Document, Files, MagicStick, Picture, DataAnalysis, Film } from '@element-plus/icons-vue'

// logo地址，没有则置为""即可
const logo = `${import.meta.env.BASE_URL}ICG_GROUP.png`

// 标题
const title = 'GaussFly: Contrastive Reinforcement Learning for Visuomotor Policies in 3D Gaussian Fields'

// 标题颜色
const title_color = '#000000'

// 标题补充，没有则置为''即可
const title_supp = ''

// 标题补充颜色
const title_supp_color = '#42B883'

// 按钮颜色
const btn_color = '#444444'

// 作者清单（包含作者姓名、身份说明、主页、地址序号）
const authors = [
  {
    name: "Yuhang Zhang",
    icon: "",
    homepage: "https://github.com/zzzzzyh111",
    address_flag: "1"
  },
  {
    name: "Mingsheng Li",
    icon: "",
    homepage: "#",
    address_flag: "1"
  },
  {
    name: "Yujing Shang",
    icon: "",
    homepage: "https://github.com/EugShang",
    address_flag: "1"
  },
  {
    name: "Zhuoyuan Yu",
    icon: "",
    homepage: "https://yuj0e.github.io/yuzhuoyuan.github.io/",
    address_flag: "2"
  },
  {
    name: "Chao Yan",
    icon: "",
    homepage: "https://faculty.nuaa.edu.cn/yanchao/zh_CN/",
    address_flag: "3"
  },
  {
    name: "Jiaping Xiao",
    icon: "",
    homepage: "https://github.com/xjp99v5",
    address_flag: "1"
  },
  {
    name: "Mir Feroskhan*",
    icon: "",
    homepage: "https://sites.google.com/view/mir-feroskhan/about",
    address_flag: "1"
  },
]

// 地址清单（包含地址名称、头像、主页、地址序号）
const addresses = [
  {
    address_flag: "1",
    name: "Nanyang Technological University",
    //icon: "./icon/home.png",
    homepage: "#"
  },
  {
    address_flag: "2",
    name: "National University of Singapore",
    //icon: "./icon/ikun.avif",
    homepage: "#"
  },
  {
    address_flag: "3",
    name: "Nanjing University of Aeronautics and Astronautics",
    //icon: "./icon/ikun.avif",
    homepage: "#"
  },
]

// 共一和通讯提示
const con_and_corresponding_author = 
  "*: Corresponding Author."


// 提供引导资料链接
const buttons = [
  {
    disabled: false,
    name: "Paper",
     link: "https://arxiv.org/abs/2604.05062",
    component: Document,
  },
  {
    disabled: false,
    name: "Video",
    link: "https://youtu.be/nwZlAvrCiY8",
    component: Film,
  },
]

</script>

<template>
  <div>

    <!-- 文章logo -->
    <el-row v-if="logo" justify="center">
      <el-image :src="logo" class="logo" fit="contain" />
    </el-row>

    <!-- 文章标题 -->
    <el-row justify="center">
      <el-col :span="20">
        <h1 class="paper-title">
          <span v-if="title" :style="{color:title_color}"> {{ title }}</span>
          <span v-if="title_supp" :style="{color:title_supp_color}"> {{ title_supp }}</span>
        </h1>
      </el-col>
    </el-row>

    <!-- 作者名单 -->
    <el-row justify="center">
      <el-col :span="20" class="author-list">
        <a v-for="author in authors" :key="author.name" :href="author.homepage" class="author-link" target="_blank" rel="noopener noreferrer">
          <span class="author">{{ author.name }}</span>
          <sup v-if="author.address_flag" class="name_sup">{{ author.address_flag }}</sup>
        </a>
      </el-col>
    </el-row>

    <!-- 地址名单 -->
    <el-row justify="center">
      <el-col :span="20" class="address-list">
        <a v-for="address in addresses" :key="address.name" :href="address.homepage" class="address-link" target="_blank" rel="noopener noreferrer">
          <span class="address">
            <sup v-if="address.address_flag" class="address_sup">{{ address.address_flag }}</sup>{{ address.name }}
          </span>
        </a>
      </el-col>
    </el-row>

    <!-- 共一和通讯提示内容 -->
    <el-row justify="center" class="con-cor">
        {{ con_and_corresponding_author }}
    </el-row>

    <!-- 强调内容 -->
    <el-row justify="center" class="emphasis" v-for="emphasis in emphases">
        {{ emphasis }}
    </el-row>

    <!-- 提供引导按钮 -->
    <el-row justify="center" style="margin-bottom: 20px;">
      <el-col :span="20">
        <el-row justify="center">
          <a :href=button.link v-for="button in buttons">
            <el-button class="guidance-button" size="default" :color="btn_color" :disabled="button.disabled" round>
              <el-icon :size="18">
                <component :is="button.component" />
              </el-icon>
              <span class="btn-text">{{ button.name }}</span>
            </el-button>
          </a>
        </el-row>
      </el-col>
    </el-row>

  </div>
</template>

<style scoped>

/* 文章标题字体、字间距、居中排布、字号 */
.paper-title {
  font-family: "MyFont", Verdana, sans-serif;
  letter-spacing: 1px;
  font-size: clamp(2.6rem, 4.4vw, 4rem);
  line-height: 1.08;
  margin: 24px auto 16px;
  max-width: 1400px;
  text-align: center;
}

/* 引导材料按钮 */
.guidance-button {
  margin: 10px 7px;
  padding: 12px 20px;
  min-height: 50px;
  box-shadow: #d8d8d8 1px 1px 1px 1px;
}

/* 作者列表属性 */
.author-list {
  margin: 14px auto 0;
  text-align: center;
  line-height: 1.45;
  max-width: 1280px;
}

.author-link {
  white-space: normal;
  color: #1f5fbf;
  text-decoration: underline;
  text-underline-offset: 0.12em;
  display: inline-block;
  margin: 0 18px 10px;
}

.author-link:hover {
  color: #15438a;
}

/* 姓名属性 */
.author {
  font-size: clamp(1.45rem, 1.9vw, 1.85rem);
  font-weight: 500;
}


/* 姓名上标属性 */
.name_sup {
  color: #606266; 
  margin-left: 3px;
}

/* 地址列表属性 */
.address-list {
  margin: 8px auto 0;
  text-align: center;
  line-height: 1.4;
  max-width: 1280px;
}

.address-link {
  white-space: normal;
  display: inline-block;
  margin: 0 22px 10px;
}

/* 地址属性 */
.address {
  font-size: clamp(1.18rem, 1.5vw, 1.45rem);
  font-weight: 500;
}

/* 地址上标属性 */
.address_sup {
  color: #606266; 
  margin-right: 1px;
}

/* 共一和通讯文字属性 */
.con-cor {
  font-family: Arial;
  font-size: 14px;
  margin: 18px 0px;
  text-align: center;
}

/* 强调信息属性 */
.emphasis {
  color: chocolate;
  font-weight: bold;
  margin: 8px;
  font-size: 22px;
  text-align: center;
}

/* 引导材料按钮文字属性 */
.btn-text {
  font-size: 21px;
  color: #ffffff;
}

.el-alert {
  margin: 10px 0 0;
}

.el-alert:first-child {
  margin: 0;
}

.logo {
  width: min(380px, 78vw);
  height: auto;
  display: block;
  margin-top: 48px;
}

/* 手机端链接样式处理 */
a:-webkit-any-link {
  text-decoration: none;
}

/* 取消鼠标焦点悬浮在链接上的颜色装饰 */
a:hover {
  color: inherit;
  border-bottom: none;
}

/* 链接装饰，取消下划线和链接颜色 */
a {
	text-decoration: None;
	color: inherit;
}

</style>
