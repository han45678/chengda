<template>
    <!--  -->
    <div class="house" v-if="info.houseInfos.length > 0">
        <div class="h-full info-box mx-auto flex flex-col items-center justify-center">
            <div class="title">建案資訊</div>
            <div class="info-items mt-4 w-full grid grid-cols-1 md:grid-cols-2 ">
                <div class="item flex items-center w-full whitespace-nowrap"
                    v-for="item in info.houseInfos" :key="item">
                    <p class="sub mr-5 pl-2 text-[#fff]" v-html="item[0]"></p>
                    <p class="whitespace-pre-line leading-normal text-left" v-html="item[1]">
                    </p>
                </div>
            </div>
        </div>
    </div>
    <!--
    <div class="house bg-[#FF3EA1] flex items-center justify-center">
            <p class=""><img src="@/section/form/dblogo.svg" alt="得邦廣告" srcset=""></p>
    </div> -->
    <div class="footer flex items-center justify-center w-full h-[40px] bg-[#302626]">
        <a href="https://www.lixin.com.tw/" target="_blank"><img class="hover:opacity-50" width="79" height="15" src="https://h35.banner.tw/img/footerlogo.svg" alt="Lixin" srcset=""></a>
        <a href="https://www.h65.tw/admin/test/login" target="_blank" class="text-white text-xs">網頁製作</a>
    </div>
</template>

<style lang="scss">
@import "@/assets/style/function.scss";

$house-c1:#FFE780;
$house-c2:#fff;
.displaynone{display: none;}
.house {
   // height: auto;
    color: $house-c2;
    font-size: size(22);
    padding: 3em 0;
    font-weight: 700;
    // background: #fff;
    // height:4em;
    img{height: 1.3em;vertical-align: middle;}
}
.info-box {
    width: 700px;

    .title {
        font-size:2.5em;
        color: $house-c1;
        margin: 0 auto .5em auto;
    }

    .info-items {
        row-gap: size(20);
        column-gap: size(20);

        .item {
            font-size: 16px;
            align-items: flex-start;
            line-height: 1.5;
            text-align: left;
            border-left: 2px solid $house-c1;

             .sub{
              color: $house-c1;
                // min-width: 4.5em;
            }
        }
    }
}

@media screen and (max-width:768px) {
.house {
    // background:#fff;
  //  height: sizem(400);
    font-size: sizem(13);
}
    .footer {
        margin-bottom: sizem(0);
        //margin-bottom: sizem(63);
    }

    .info-box {
        width: sizem(330);
        padding: 0;

        .title {
            font-size: sizem(29);
            width: auto;
        }

        .info-items {
            row-gap: sizem(20);
            .item {
                font-size:16px;
            }
        }
    }

}
</style>

<script setup>
import info from "@/info"


</script>