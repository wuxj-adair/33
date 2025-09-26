<script setup lang="ts">
import type {
    IPartLocateInfoQuery,
    AnimalInfo
} from "@/types";
import {
    queryECU,
    queryNodeLocation,
    getAnimalInfo,
} from "@/api/partLocateInfo";
import { getParameterByName, isAndroid, measureTextWidth } from "@/utils";
import { showImagePreview, showDialog, showToast } from "vant";
import { useI18n } from "vue-i18n";
import { debounce } from 'lodash';
import { mockData3 as mockData } from "./mockData";
import { useRoute } from 'vue-router';
const route = useRoute();
const { t } = useI18n();
let isPreview = false;

const hasDriveType = ref(false);
const checked = ref(localStorage.getItem('driveType') === 'RHD');
const active = ref(0);

const isTest = ref(0);
isTest.value = getParameterByName("test");

/**
 * 根据指定字段数组去重数组元素
 *
 * @param arr 待去重的数组
 * @param fields 指定用于去重的字段数组
 * @returns 返回去重后的数组
 */
function uniqueByFields<T>(arr: T[], fields: (keyof T)[]): T[] {
    const seen = new Set<string>();
    return arr.filter((item: T) => {
        const key = fields.map(field => item[field]?.toString() ?? '').join('|');
        if (!seen.has(key)) {
            seen.add(key);
            return true;
        }
        return false;
    });
}
/**
 * 使用JSON字符串化方式比较两个对象是否相等
 *
 * @param obj1 需要比较的第一个对象
 * @param obj2 需要比较的第二个对象
 * @returns 如果两个对象深度相等，则返回true；否则返回false
 */
function deepEqualUsingJSON(obj1: Object, obj2: Object) {
    return JSON.stringify(obj1) === JSON.stringify(obj2);
}
function loadImage(url: string) {
    return new Promise((resolve, reject) => {
        const img = new Image();
        img.onload = () => resolve(img);
        img.onerror = reject;
        img.src = url;
    });
}
function locateFilter(partLocate: any, query: any, fields: any) {
    let uniquePartLocate = partLocate; //uniqueByFields(partLocate, fields);

    if (uniquePartLocate.length > 1 && query.isCheckRpo) {
        isCheckRpo.value = true;
        try {
            let partLocateString = (<any>window).DataFlowInterface.jsCallAndroidMethod("filterEcuLocatMapByRpoInfo", JSON.stringify(uniquePartLocate));
            uniquePartLocate = uniqueByFields(JSON.parse(partLocateString), ['moduLocDesp', 'compLocDgmFinUrl', 'pointLocation', 'config']);
        } catch (err) {
            console.log("安卓filterEcuLocatMapByRpoInfo err ===", err)
        }
    }
    return uniquePartLocate
}

let networkAbnormal = ref(false);

let partLocateInfoQueryOld: IPartLocateInfoQuery;

let pending = ref(false);
let isAnimationShow = ref(false);
let hasLoadImage = ref(false);

const baseUrl = ref("");
let directionBefore = ""; //"Sedan_Bottom"  "Sedan_FR45"  "Sedan_FL45"  Sedan_RR45
let isReverse = ref(false);// 动画：正序/反序

const animalInfo = ref({} as AnimalInfo);
let dynamicImageUrl = ref("");
let dynamicDirection = ref("");

const partLocateInfo = ref([] as any);

const arrow = ref(null);
const isScrolledDown = ref(false);
//  Sedan\SUV\Pickup2\Pickup4
let arry05 = [
    "Sedan_LeftAB_Sedan_RL45",
    "Sedan_RightAB_Sedan_RR45",
    "Sedan_RL45_Sedan_LeftAB",
    "Sedan_RR45_Sedan_RightAB",
];
let arry10 = [
    "Sedan_Bottom_Sedan_FR45",
    "Sedan_FL45_Sedan_FR45",
    "Sedan_FL45_Sedan_LeftAB",
    "Sedan_FR45_Sedan_Bottom",
    "Sedan_FR45_Sedan_FL45",
    "Sedan_FR45_Sedan_RightAB",
    "Sedan_FR45_Sedan_Side",
    "Sedan_FR45_Sedan_Upper",
    "Sedan_LeftAB_Sedan_FL45",
    "Sedan_RightAB_Sedan_FR45",
    "Sedan_RL45_Sedan_RR45",
    "Sedan_RR45_Sedan_RL45",
    "Sedan_Upper_Sedan_FR45",
    "Sedan_Side_Sedan_FR45",
];
let arry15 = [
    "Sedan_FR45_Sedan_RR45",
    "Sedan_FL45_Sedan_RL45",
    "Sedan_LeftAB_Sedan_RR45",
    "Sedan_RightAB_Sedan_RL45",
    "Sedan_RL45_Sedan_RightAB",
    "Sedan_RR45_Sedan_FR45",
    "Sedan_RR45_Sedan_LeftAB",
    "Sedan_RL45_Sedan_FL45",
];
let arry20 = [
    "Sedan_Bottom_Sedan_FL45",
    "Sedan_Bottom_Sedan_LeftAB",
    "Sedan_Bottom_Sedan_RightAB",
    "Sedan_Bottom_Sedan_RL45",
    "Sedan_Bottom_Sedan_RR45",
    "Sedan_Bottom_Sedan_Side",
    "Sedan_Bottom_Sedan_Upper",
    "Sedan_FL45_Sedan_Bottom",
    "Sedan_FL45_Sedan_RightAB",
    "Sedan_FL45_Sedan_RR45",
    "Sedan_FL45_Sedan_Side",
    "Sedan_FL45_Sedan_Upper",
    "Sedan_FR45_Sedan_LeftAB",
    "Sedan_FR45_Sedan_RL45",
    "Sedan_LeftAB_Sedan_Bottom",
    "Sedan_LeftAB_Sedan_FR45",
    "Sedan_LeftAB_Sedan_RightAB",
    "Sedan_LeftAB_Sedan_Side",
    "Sedan_LeftAB_Sedan_Upper",
    "Sedan_RightAB_Sedan_Bottom",
    "Sedan_RightAB_Sedan_FL45",
    "Sedan_RightAB_Sedan_LeftAB",
    "Sedan_RightAB_Sedan_Side",
    "Sedan_RightAB_Sedan_Upper",
    "Sedan_RL45_Sedan_Bottom",
    "Sedan_RL45_Sedan_FR45",
    "Sedan_RL45_Sedan_Side",
    "Sedan_RL45_Sedan_Upper",
    "Sedan_RR45_Sedan_Bottom",
    "Sedan_RR45_Sedan_FL45",
    "Sedan_RR45_Sedan_Side",
    "Sedan_RR45_Sedan_Upper",
    "Sedan_Side_Sedan_Bottom",
    "Sedan_Side_Sedan_FL45",
    "Sedan_Side_Sedan_LeftAB",
    "Sedan_Side_Sedan_RightAB",
    "Sedan_Side_Sedan_RL45",
    "Sedan_Side_Sedan_RR45",
    "Sedan_Side_Sedan_Upper",
    "Sedan_Upper_Sedan_Bottom",
    "Sedan_Upper_Sedan_FL45",
    "Sedan_Upper_Sedan_LeftAB",
    "Sedan_Upper_Sedan_RightAB",
    "Sedan_Upper_Sedan_RL45",
    "Sedan_Upper_Sedan_RR45",
    "Sedan_Upper_Sedan_Side",
];

const isCheckRpo = ref(false);
function initLocation(partLocateInfoQuery: IPartLocateInfoQuery, retry: boolean) {
    if (instanceImagePreview) {
        instanceImagePreview.close();
        instanceImagePreview = null;
    }
    if (!retry && deepEqualUsingJSON(partLocateInfoQuery, partLocateInfoQueryOld)) {
        return false;
    }
    partLocateInfoQueryOld = partLocateInfoQuery;
    isCheckRpo.value = false; //目前只有ECU部件位置图才有可能设置为true，所以公共启始都设置为false
    isScrolledDown.value = false;
    return true;
};


(window as any).showLoading = function () {
    pending.value = true;
};
/**
 * @description: ECU部件位置图
 * @return {*}
 */
(window as any).setPartLocate = debounce(async function (
    partLocateInfoQueryParam: any, retry: boolean
) {
    let isQuery = true
    let partLocateInfoQuery = null
    let partLocateData = null
    if ('isQuery' in partLocateInfoQueryParam) {
        partLocateInfoQuery = partLocateInfoQueryParam.partLocateInfoQuery
        isQuery = partLocateInfoQueryParam.isQuery
        partLocateData = partLocateInfoQueryParam.data
    } else {
        partLocateInfoQuery = partLocateInfoQueryParam
    }
    if (!isPreview && !initLocation(partLocateInfoQuery, retry)) {
        return;
    }
    active.value = 0;
    pending.value = true;
    hasLoadImage.value = false;
    isReverse.value = false;
    isAnimationShow.value = false;
    window.scrollTo({
        top: 0,
        behavior: 'smooth' // 平滑滚动
    });
    if (!navigator.onLine) {
        pending.value = false;
        networkAbnormal.value = true;
        return;
    }
    let partLocate: any = {};

    if (isQuery) {
        partLocate = await queryECU(partLocateInfoQuery);
    } else {
        partLocate = partLocateData.data;
    }
    if (partLocate?.code === 'ECONNABORTED') {
        networkAbnormal.value = true;
        pending.value = false;
        return;
    } else {
        networkAbnormal.value = false;
    }
    if (partLocate == null) {
        // 正常情况不能提前赋值partLocateInfo，为了图片加载成功后再更新显示
        partLocateInfo.value = partLocate;

        return
    }
    if (isQuery) {
        partLocate = locateFilter(partLocate, partLocateInfoQuery, ['moduLocDesp', 'compLocDgmFinUrl', 'pointLocation', 'config']);
    } else {
        partLocate = uniqueByFields(partLocate, ['moduLocDesp', 'compLocDgmFinUrl', 'pointLocation', 'config']);
    }
    judgeHasDriveType(partLocate);
    // 获取当前舵的第一个元素
    const currentDriveTypePartLocate = partLocate.filter((item: any) => !hasDriveType.value || item.driveType === (checked.value ? 'RHD' : 'LHD'));
    let direction = (currentDriveTypePartLocate.length > 0 ? currentDriveTypePartLocate[0].animEfec : partLocate[0].animEfec) || "Sedan_FR45"; // { direction: "Sedan_FR45" };  { direction: directionCurent };
    let animalFileType = direction.split("_")[0]  //, "animalFileType": "Sedan" 
    let animalFileTypeReq = animalFileType.includes("-RHD") ? animalFileType.replace("-RHD", "") : animalFileType
    if (baseUrl.value === "") {
        arry05 = arry05.map(str => str.replace(/Sedan/g, animalFileType));
        arry10 = arry10.map(str => str.replace(/Sedan/g, animalFileType));
        arry15 = arry15.map(str => str.replace(/Sedan/g, animalFileType));
        arry20 = arry20.map(str => str.replace(/Sedan/g, animalFileType));
        animalInfo.value = await getAnimalInfo({ ...partLocateInfoQuery, animalFileType: `${animalFileTypeReq},${animalFileTypeReq}-RHD` });
    }
    baseUrl.value = animalInfo.value.baseUrl;
    nextTick(async () => {
        //没有前一个方向或者同一个方向，则直接加载图片，不需要转场动画
        if (directionBefore === "" || directionBefore === direction || !isAndroid()) {
            console.log("setPartLocate-directionBefore,direction", directionBefore, direction);
            await loadImage(partLocate[0].compLocDgmFinUrl);
            pending.value = false;
            partLocateInfo.value = partLocate;

            directionBefore = direction;
            return;
        }
        //看是否有正序的，否则反序
        if (
            arry05.includes(`${directionBefore}_${direction}`) ||
            arry10.includes(`${directionBefore}_${direction}`) ||
            arry15.includes(`${directionBefore}_${direction}`) ||
            arry20.includes(`${directionBefore}_${direction}`)
        ) {
            dynamicDirection.value = `${directionBefore}_${direction}`;
        } else {
            // 反序
            isReverse.value = true;
            dynamicDirection.value = `${direction}_${directionBefore}`;
        }
        // 找到对应的转场动画对象
        const dynamicObj = animalInfo.value.files.find(
            (file) => file.name === dynamicDirection.value
        );

        // 如果找到匹配的转场动画对象，则输出对应的path值
        if (dynamicObj) {
            dynamicImageUrl.value = baseUrl.value + dynamicObj.path;
            directionBefore = direction;
            Promise.all([
                loadImage(dynamicImageUrl.value),
                loadImage(partLocate[0].compLocDgmFinUrl)
            ]).then((images) => {
                console.log("setPartLocate-动画准备开始", JSON.stringify(partLocate[0]));
                // 两张图片都成功加载后
                const isDynamicImageIncluded = images.some((img: any) => img.currentSrc === dynamicImageUrl.value);
                const iscompLocDgmFinUrlIncluded = images.some((img: any) => img.currentSrc === partLocate[0].compLocDgmFinUrl);
                if (!isDynamicImageIncluded || !iscompLocDgmFinUrlIncluded) {
                    return
                }
                console.log("setPartLocate-动画开始", JSON.stringify(partLocate[0]));
                pending.value = false;
                hasLoadImage.value = true;
                isAnimationShow.value = true;
                // directionBefore = direction;
                partLocateInfo.value = partLocate;

                nextTick(async () => {
                    const loadingCarElement = document.querySelector(".loading-car") as HTMLElement;
                    const animationEndHandler = () => {
                        isAnimationShow.value = false;

                        loadingCarElement.removeEventListener("animationend", animationEndHandler);
                    };
                    // loadingCarElement.addEventListener("animationend", animationEndHandler, { once: true });
                    try {
                        loadingCarElement.addEventListener("animationend", animationEndHandler, { once: true });
                    } catch (error) {
                        console.error("动画异常:", error);
                        loadingCarElement.removeEventListener("animationend", animationEndHandler);
                        isAnimationShow.value = false;

                    }
                });
                console.log("两张图片加载成功");
            }).catch((error) => {
                // 有任何一个图片加载失败
                console.error("图片加载失败：", error);
            });
        } else {
            console.log("未找到", dynamicImageUrl.value);
        }
    });
}, 900);


const retry = () => {
    if (partLocateInfoQueryOld.ecuId) {
        (window as any).setPartLocate(partLocateInfoQueryOld, true);
    } else {
        (window as any).setNodeLocate(partLocateInfoQueryOld, true);
    }
};
let instanceImagePreview: any = null;
const imagePreview = (urls: string[]) => {
    instanceImagePreview = showImagePreview({
        images: urls,
        showIndex: false,
        overlayStyle: {
            backgroundColor: 'rgb(244, 244, 244)',
        },
        closeOnClickImage: false,
        closeable: true,
        closeIcon: '/image/system/zoom-in.svg'
    });
};

function judgeHasDriveType(partLocate: any) {
    const hasRHD = partLocate.some((item: any) => item.driveType && item.driveType === "RHD")
    const hasLHD = partLocate.some((item: any) => item.driveType && item.driveType === "LHD")
    hasDriveType.value = hasRHD && hasLHD;
}

function showConfigDetail(event: Event, message: string) {
    event.stopPropagation();
    event.preventDefault();
    showDialog({
        teleport: "#tabsContainer",
        title: t('commom.configurationDetails'),
        message,
        theme: 'round-button',
        confirmButtonColor: 'linear-gradient(180deg, #0E81FF 0%, #0072EE 99.58%)'
    }).then(() => {
    });
}
const showConfigToast = ref(false);
const toastConfigText = ref('');
const toastPosition = ref({ left: 0, top: 0, bottom: 0 });
const toastRef = ref<HTMLElement | null>(null);

function handleThumbTouchStart(config: string, event: TouchEvent) {
    const target = event.target as HTMLElement;
    updateToastPosition(config, target);
}

let touchMoveTimer: number | null = null;

function handleThumbTouchMove(event: TouchEvent) {
    // 防抖处理
    if (touchMoveTimer) {
        clearTimeout(touchMoveTimer);
    }

    touchMoveTimer = setTimeout(() => {
        // 获取触摸点坐标
        const touch = event.touches[0];
        if (!touch) return;

        // 通过坐标获取当前触摸的元素
        const elementFromPoint = document.elementFromPoint(touch.clientX, touch.clientY) as HTMLElement;
        if (!elementFromPoint || !elementFromPoint.classList.contains('thumbnail')) {
            showConfigToast.value = false;
            return;
        }

        // 从数据中找到对应的config
        const filteredItems = partLocateInfo.value.filter((item: any) =>
            !hasDriveType.value || item.driveType === (checked.value ? 'RHD' : 'LHD')
        );

        // 通过图片src找到对应的配置信息
        const imgSrc = elementFromPoint.getAttribute('src');
        const matchedItem = filteredItems.find((item: any) => item.thumbnail === imgSrc);

        // config或nodeName
        const configValue = (matchedItem?.config && matchedItem.config.trim() !== '' && matchedItem.config !== '*')
            ? matchedItem.config
            : matchedItem?.nodeName;

        if (configValue) {
            updateToastPosition(configValue, elementFromPoint);
        } else {
            // 如果没有有效的config信息，隐藏提示框
            showConfigToast.value = false;
        }
    }, 40);
}

function updateToastPosition(config: string, target: HTMLElement) {
    const rect = target.getBoundingClientRect();
    toastConfigText.value = config;
    showConfigToast.value = true;
    nextTick(() => {
        if (toastRef.value) {
            const toastWidth = toastRef.value.offsetWidth;
            const toastHeight = toastRef.value.offsetHeight;
            const triangleHeight = 8;
            // 计算 left，使提示框居中于图片
            let left = rect.left + rect.width / 2 - toastWidth / 2;
            left = Math.max(left, 10);
            left = Math.min(left, window.innerWidth - toastWidth - 10);
            // 计算 top，使提示框在图片正上方
            let top = rect.top - toastHeight - triangleHeight;
            if (top < 10) top = rect.bottom + triangleHeight;
            toastPosition.value = { left, top, bottom: rect.top };
            // 直接设置 style
            toastRef.value.style.left = left + 'px';
            toastRef.value.style.top = top + 'px';
        }
    });
}

function handleThumbTouchEnd() {
    // 清理定时器
    if (touchMoveTimer) {
        clearTimeout(touchMoveTimer);
        touchMoveTimer = null;
    }
    showConfigToast.value = false;
}

function handleThumbClick() {
    // 点击时不显示 config 方块提示
    showConfigToast.value = false;
}

function handleSwitchChange(val: boolean) {
    localStorage.setItem('driveType', val ? 'RHD' : 'LHD');
    const currentDriveTypePartLocate = partLocateInfo.value.filter((item: any) => item.driveType === (val ? 'RHD' : 'LHD'));
    if (currentDriveTypePartLocate.length > 0 && currentDriveTypePartLocate[0].animEfec) {
        directionBefore = currentDriveTypePartLocate[0].animEfec;
    }
}
route.query.mock === '1' && (window as any).setPartLocate(mockData);
route.query.mock === '2' && setTimeout(() => {
    const carData = localStorage.getItem("carData");
    if (carData) {
        (window as any).setPartLocate(JSON.parse(carData));
    }
}, 1000);
</script>
<template>
    <van-empty v-if="partLocateInfo == null" image="image/system/empty.png" :description="t('network.noData')" />
    <div class="loading-container">
        <van-loading size="26px" v-if="pending"></van-loading>
    </div>
    <van-empty v-show="networkAbnormal" image="image/system/networkAbnormal.png"
        :description="t('network.networkAbnormal')">
        <van-button type="primary" style="width: 56.7656px;" class="retry-button" :disabled="pending" @click="retry">{{
            t('commom.retry')
            }}</van-button>
    </van-empty>
    <template v-if="!networkAbnormal">
        <div class="loading-car" v-if="hasLoadImage" :class="'animation' +
            (arry05.includes(dynamicDirection)
                ? '-05'
                : arry10.includes(dynamicDirection)
                    ? '-10'
                    : arry15.includes(dynamicDirection)
                        ? '-15'
                        : '-20') +
            (isReverse ? '-reverse' : '')
            " :style="{
        background: `url(${dynamicImageUrl}) no-repeat`,
    }" style="width: 400px; height: 400px;top: 10px">
        </div>
        <div v-show="isCheckRpo && partLocateInfo.length > 1 && !partLocateInfo[0].config && !(partLocateInfo.length === 2 && partLocateInfo[0].driveType === partLocateInfo[1].driveType)"
            class="title">
            {{ t('partLocation.ECUReminder') }}
        </div>
        <van-switch v-if="hasDriveType" v-model="checked" class="switch" size="22px" @change="handleSwitchChange">
            <template #node>
                <div class="icon-wrapper">
                    <van-icon name="/image/system/vector.svg" />
                </div>
            </template>
            <template #background>
                <div class="switch-text" :class="{ 'switch-active': checked }"> {{ checked ? 'RHD' : 'LHD' }}
                </div>
            </template>
        </van-switch>
        <!-- config 轻提示 -->
        <div v-if="showConfigToast" class="config-toast" ref="toastRef" :style="{
            // left: toastPosition.left + 'px',
            // bottom: '50px'
        }">
            <div class="config-toast-content">{{ toastConfigText }}</div>
            <div class="config-toast-triangle"></div>
        </div>
        <van-tabs id="tabsContainer" v-model:active="active"
            :style="{ visibility: isAnimationShow ? 'hidden' : 'visible' }" class="tabs-container"
            style="height: 400px;" swipeable animated>
            <van-tab
                v-for="(item, index) in partLocateInfo.filter((item: any) => !hasDriveType || item.driveType === (checked ? 'RHD' : 'LHD'))"
                :key="index">
                <template #title
                    v-if="partLocateInfo.filter((item: any) => !hasDriveType || item.driveType === (checked ? 'RHD' : 'LHD')).length > 1">
                    <img v-if="item.thumbnail" :src="item.thumbnail" class="thumbnail"
                        @touchstart.passive="(e: TouchEvent) => handleThumbTouchStart(item.config || item.nodeName, e)"
                        @touchmove.passive="handleThumbTouchMove" @touchend.passive="handleThumbTouchEnd"
                        @touchcancel.passive="handleThumbTouchEnd" @click="handleThumbClick" />
                </template>
                <div class="show-car-container" style="height: 400px">
                    <!--ECU部件位置图 -->
                    <template v-if="isCheckRpo">
                        <div class="config" v-if="partLocateInfo[0].config !== ''">
                            <van-text-ellipsis v-if="item.config !== '' && item.config !== '*'"
                                :class="hasDriveType ? 'text-ellipsis' : 'text-ellipsis-long'" rows="2"
                                :content="t('partLocation.suitable') + ': ' + item.config" :key="item.config">
                                <template #action="">
                                    <span @click="showConfigDetail($event, item.config)">{{ t('commom.details')
                                        }}</span>
                                </template>
                            </van-text-ellipsis>
                        </div>
                        <div class="config"
                            v-if="isCheckRpo && partLocateInfo.length > 1 && !partLocateInfo[0].config && !(partLocateInfo.length === 2 && partLocateInfo[0].driveType !== partLocateInfo[1].driveType)">
                            {{ t('commom.location') }}{{ index + 1 }}
                        </div>
                    </template>
                    <template v-else>
                        <div class="config" v-if="item.config">
                            <van-text-ellipsis v-if="item.config !== '' && item.config !== '*'"
                                :class="hasDriveType ? 'text-ellipsis' : 'text-ellipsis-long'" rows="2"
                                :content="t('partLocation.suitable') + ': ' + item.config" :key="item.config">
                                <template #action="">
                                    <span @click="showConfigDetail($event, item.config)">{{ t('commom.details')
                                        }}</span>
                                </template>
                            </van-text-ellipsis>
                        </div>
                    </template>
                    <!--总线节点位置图，多个显示nodeName  -->
                    <div class="config" v-if="partLocateInfo.length > 1">
                        <van-text-ellipsis v-if="item.nodeName && item.nodeName !== '' && item.nodeName !== '*'"
                            :class="hasDriveType ? 'text-ellipsis' : 'text-ellipsis-long'" rows="2"
                            :content="t('partLocation.suitable') + ': ' + item.nodeName" :key="item.nodeName">
                            <template #action="">
                                <span @click="showConfigDetail($event, item.nodeName)">{{ t('commom.details') }}</span>
                            </template>
                        </van-text-ellipsis>
                    </div>
                    <div class="show-car" style="width: 400px; height: 400px"
                        :style="{ backgroundImage: `url(${item.compLocDgmFinUrl})`, top: '10px', }">
                        <div class="tip-line" v-show="index === active" :style="{
                            left: +item.pointLocation.split(',')[0] + 6 / 2 + 1 + 'px',
                            top: item.config ? Math.floor(item.config.length / 42) * 9 + 26 + 'px' : '26px', //item.moduDetsDgmUrl ? '4px' : '26px',
                            height: +item.pointLocation.split(',')[1] - (item.config ? (Math.floor(item.config.length / 42) * 9 + 26) : 26) + 'px',// +item.pointLocation.split(',')[1] - (item.moduDetsDgmUrl ? 4 : 26) + 'px',
                        }"></div>
                        <div class="car-dot" v-show="index === active" :style="{
                            left: item.pointLocation.split(',')[0] + 'px',
                            top: item.pointLocation.split(',')[1] + 'px',
                            border: '2px solid #007aff',
                            width: '6px',
                            height: '6px',
                        }"></div>
                        <div class="car-tip" v-show="index === active" :style="{
                            left: (() => {
                                const x = +item.pointLocation.split(',')[0];
                                // 使用多语言字符文本宽度测量
                                const tipWidth = Math.min(measureTextWidth(item.moduLocDesp) + 14, 400);
                                if (x - tipWidth / 2 < 0) return tipWidth / 2 + 'px'; // 左边界
                                if (x + tipWidth / 2 > 410) return (410 - tipWidth / 2) + 'px'; // 右边界
                                return x + 'px';
                            })(),
                            top: item.config ? Math.floor(item.config.length / 42) * 9 + 26 + 'px' : '26px',
                            maxWidth: '400px',
                            whiteSpace: measureTextWidth(item.moduLocDesp) <= 120 ? 'nowrap' : '',
                        }" @click="item.moduDetsDgmUrl && imagePreview([item.moduDetsDgmUrl])">
                            <div class="img-container" v-if="item.moduDetsDgmUrl">
                                <van-icon class="scale-icon" size="20" name="/image/system/zoom-out.svg" />
                                <img :src="item.moduDetsDgmUrl" alt="" />
                            </div>
                            {{ item.moduLocDesp }}
                        </div>
                    </div>
                </div>
            </van-tab>
        </van-tabs>
    </template>
</template>

<style lang="scss" scoped>
.loading-view {
    .loading-wrapper {
        display: flex;
        justify-content: center;
        align-items: center;
        height: 400px;
    }
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.5s;
}

.fade-enter,
.fade-leave-to {
    opacity: 0;
}

#container {
    position: relative;
    width: 100vw;
    height: 100vh;
}

.loading-container {
    position: fixed;
    top: 10px;
    left: 15px;
    z-index: 2;
}

.loading-car-container {
    position: relative;
    width: 100vw;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: var(--app-gray-bg-color);
    // background: tranparent;
    box-sizing: border-box;
    overflow-y: scroll;
}

.tip-line {
    position: absolute;
    background: #001021;
    width: 1px;
}

.car-dot {
    position: absolute;
    border-radius: 50%;
    background: #51e4ff;
}

.title {
    width: 100%;
    box-sizing: border-box;
    padding: 0 0 15px 15px;
    font-size: 19px;
    color: #001021;
}

.config {
    position: absolute;
    font-size: 19px;
    z-index: 1;
    padding: 0 16px;
    left: 0;

    .text-ellipsis {
        width: 500px;
    }

    .text-ellipsis-long {
        // width: 600px;
    }
}

.car-tip {
    position: absolute;
    background: rgb(244, 244, 244);
    border: 1px solid #001021;
    border-radius: 6px;
    padding: 10px;
    word-wrap: break-word;
    overflow-wrap: break-word;
    width: max-content; //fit-content;
    transform: translate(-50%, 0);
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;

    .scale-icon {
        position: absolute;
        top: 0;
        right: 0;
        z-index: 2;
        // width: 30px;
        // height: 30px;
    }

    .img-container {
        position: relative;
        height: 80px;
        margin-bottom: 5px;

        img {
            height: 100%;
        }
    }
}

.show-car-container {
    width: 100%;
    display: flex;
    justify-content: center;
    position: relative;
}

.show-car {
    font-size: 18px;
    font-family: "HarmonyOS Sans SC";
    color: #001021;
    position: absolute;
    // background: var(--app-gray-bg-color) url(/image/loading/show.webp) round;
    background: var(--app-gray-bg-color) url() round;
}

.animation-05 {
    animation: run05 0.5s 1;
}

.animation-10 {
    animation: run10 1s 1;
}

.animation-15 {
    animation: run15 1.5s 1;
}

.animation-20 {
    animation: run20 2s 1;
}

.animation-05-reverse {
    animation: run05-reverse 0.5s 1;
}

.animation-10-reverse {
    animation: run10-reverse 1s 1;
}

.animation-15-reverse {
    animation: run15-reverse 1.5s 1;
}

.animation-20-reverse {
    animation: run20-reverse 2s 1;
}

.loading-car {
    position: absolute;
    // width: 400px; /* px-to-viewport-ignore */
    animation-timing-function: steps(1);
}

@keyframes run05 {
    0% {
        background-position: 0 0;
    }

    @for $i from 1 through 30 {
        $positionX: if($i >=20,
                if($i >=40, calc(-400px * ($i - 40)), calc(-400px * ($i - 20))),
                calc(-400px * $i));
        $positionY: if($i >=20,
                if($i >=40, calc(-400px * 2), calc(-400px * 1)),
                0);

        #{3.3333* $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: calc(-400px * 9) calc(-400px * 2);
    }
}

@keyframes run05-reverse {
    0% {
        background-position: calc(-400px * 19) calc(-400px * 2);
    }

    @for $i from 1 through 60 {
        $positionX: if($i >=20,
                if($i >=40, calc(-400px * (60 - $i)), calc(-400px * (40 - $i))),
                calc(-400px * (20 - $i)));
        $positionY: if($i >=20,
                if($i >=40, 0, calc(-400px * 1)),
                calc(-400px * 2));

        #{3.3333 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: 0 0;
    }
}

@keyframes run10 {
    0% {
        background-position: 0 0;
    }

    @for $i from 1 through 60 {
        $positionX: if($i >=20,
                if($i >=40, calc(-400px * ($i - 40)), calc(-400px * ($i - 20))),
                calc(-400px * $i));
        $positionY: if($i >=20,
                if($i >=40, calc(-400px * 2), calc(-400px * 1)),
                0);

        #{1.6667 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: calc(-400px * 19) calc(-400px * 2);
    }
}

@keyframes run10-reverse {
    0% {
        background-position: calc(-400px * 19) calc(-400px * 2);
    }

    @for $i from 1 through 60 {
        $positionX: if($i >=20,
                if($i >=40, calc(-400px * (60 - $i)), calc(-400px * (40 - $i))),
                calc(-400px * (20 - $i)));
        $positionY: if($i >=20,
                if($i >=40, 0, calc(-400px * 1)),
                calc(-400px * 2));

        #{1.6667 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: 0 0;
    }
}

@keyframes run15 {
    0% {
        background-position: 0 0;
    }

    @for $i from 1 through 90 {
        $positionX: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80, calc(-400px * ($i - 80)), calc(-400px * ($i - 60))),
                        calc(-400px * ($i - 40))),
                    calc(-400px * ($i - 20))),
                calc(-400px * $i));
        $positionY: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80, calc(-400px * 4), calc(-400px * 3)),
                        calc(-400px * 2)),
                    calc(-400px * 1)),
                0);

        #{1.1111 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: calc(-400px * 9) calc(-400px * 4);
    }
}

@keyframes run15-reverse {
    0% {
        background-position: calc(-400px * 9) calc(-400px * 4);
    }

    @for $i from 1 through 120 {
        $positionX: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100, calc(-400px * (120 - $i)), calc(-400px * (100 - $i))),
                            calc(-400px * (80 - $i))),
                        calc(-400px * (60 - $i))),
                    calc(-400px * (40 - $i))),
                calc(-400px * (20 - $i)));
        $positionY: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80, if($i >=100, 0, calc(-400px * 1)), calc(-400px * 2)),
                        calc(-400px * 3)),
                    calc(-400px * 4)),
                calc(-400px * 5));

        #{1.1111 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: 0 0;
    }
}

@keyframes run20 {
    0% {
        background-position: 0 0;
    }

    @for $i from 1 through 120 {
        $positionX: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100, calc(-400px * ($i - 100)), calc(-400px * ($i - 80))),
                            calc(-400px * ($i - 60))),
                        calc(-400px * ($i - 40))),
                    calc(-400px * ($i - 20))),
                calc(-400px * $i));
        $positionY: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100, calc(-400px * 5), calc(-400px * 4)),
                            calc(-400px * 3)),
                        calc(-400px * 2)),
                    calc(-400px * 1)),
                0);

        #{0.8333 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: calc(-400px * 19) calc(-400px * 5);
    }
}

@keyframes run20-reverse {
    0% {
        background-position: calc(-400px * 19) calc(-400px * 5);
    }

    @for $i from 1 through 120 {
        $positionX: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100, calc(-400px * (120 - $i)), calc(-400px * (100 - $i))),
                            calc(-400px * (80 - $i))),
                        calc(-400px * (60 - $i))),
                    calc(-400px * (40 - $i))),
                calc(-400px * (20 - $i)));
        $positionY: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80, if($i >=100, 0, calc(-400px * 1)), calc(-400px * 2)),
                        calc(-400px * 3)),
                    calc(-400px * 4)),
                calc(-400px * 5));

        #{0.8333 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: 0 0;
    }
}

@keyframes run150 {
    0% {
        background-position: 0 0;
    }

    @for $i from 1 through 150 {
        $positionX: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100,
                                if($i >=120,
                                    if($i >=140,
                                        calc(-400px * ($i - 140)),
                                        calc(-400px * ($i - 120))),
                                    calc(-400px * ($i - 100))),
                                calc(-400px * ($i - 80))),
                            calc(-400px * ($i - 60))),
                        calc(-400px * ($i - 40))),
                    calc(-400px * ($i - 20))),
                calc(-400px * $i));
        $positionY: if($i >=20,
                if($i >=40,
                    if($i >=60,
                        if($i >=80,
                            if($i >=100,
                                if($i >=120, calc(-400px * 6), calc(-400px * 5)),
                                calc(-400px * 4)),
                            calc(-400px * 3)),
                        calc(-400px * 2)),
                    calc(-400px * 1)),
                0);

        #{0.6667 * $i}% {
            background-position: $positionX $positionY;
        }
    }

    100% {
        background-position: calc(-400px * 9) calc(-400px * 6);
    }
}

// .arrow {
//   width: 0;
//   height: 0;
//   border-left: 5px solid transparent;
//   border-right: 5px solid transparent;
//   border-top: 5px solid black;
//   animation: arrow-down 1s infinite alternate;
// }

// @keyframes arrow-down {
//   from {
//     transform: translateY(0);
//   }

//   to {
//     transform: translateY(10px);
//   }
// }


.down-arrow {
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translate(-50%, 30%);
    z-index: 2;
    display: flex;
    align-items: center;

    svg {
        // width: 75px;
        // height: 65px;
        transform: scale(0.4);
        fill: #969799;

        polygon {
            // fill: #969799;
            stroke: #969799;
            stroke-width: 3;
        }
    }

    @keyframes arrow-animation {
        0% {
            opacity: 0.5;
        }

        33.33% {
            opacity: 0.75;
        }

        66.66% {
            opacity: 1;
        }

        100% {
            opacity: 0.75;
        }
    }

    polygon.arrow-top {
        animation: arrow-animation 1s linear infinite;
    }

    polygon.arrow-middle {
        animation: arrow-animation 1s linear infinite 1.3s;
    }

    polygon.arrow-bottom {
        animation: arrow-animation 1s linear infinite 2.5s;
    }
}

.retry-button {
    font-size: 19px;
}

::v-deep(.van-image-preview__close-icon .van-icon__image) {
    width: 65px;
    height: 65px;
    margin-top: 32px;
    margin-right: -9px;
}

.switch {
    --van-switch-width: 100px;
    background: #0072EE;
    position: fixed;
    right: 10px;
    top: 0;
    z-index: 9999;

    .icon-wrapper {
        i {
            width: 1em;
            height: 1em;
            margin-bottom: 5px;

            ::v-deep(.van-icon__image) {
                width: 0.5em;
                height: 0.5em;
                position: absolute;
                left: 0;
                right: 0;
                top: 0;
                bottom: 0;
                margin: auto;
            }
        }
    }

    .switch-text {
        height: 100%;
        display: flex;
        align-items: center;
        position: absolute;
        right: 0;
        color: #FFF;
        text-align: center;
        font-family: "HarmonyOS Sans SC";
        font-size: 20px;
        font-style: normal;
        font-weight: 400;
        padding-right: 16px;
    }

    .switch-active {
        padding-right: 44px;
    }
}

.config-toast {
    position: fixed;
    z-index: 99999;
    // width: 180px;
    max-width: 280px;
    background: #333;
    color: #fff;
    border-radius: 8px;
    padding: 8px 12px;
    text-align: center;
    font-size: 20px;
    pointer-events: none;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.18);

    .config-toast-content {
        min-height: 24px;
        word-break: break-all;
    }

    .config-toast-triangle {
        position: absolute;
        left: 50%;
        transform: translateX(-50%);
        bottom: -7px;
        width: 0;
        height: 0;
        border-left: 10px solid transparent;
        border-right: 10px solid transparent;
        border-top: 8px solid #333;
    }
}
</style>
<style lang="scss" scoped>
.tabs-container {
    display: flex;
    flex-grow: 0;
    flex-direction: column-reverse;
    width: 100%;
    background: var(--app-gray-bg-color);
}

.thumbnail {
    width: 63px;
    height: 63px;
    border-radius: 4px;
    object-fit: cover;
    cursor: pointer;
    border: 1px solid rgba(0, 16, 33, 0.20);
}

:deep(.van-tab--active) {
    .thumbnail {
        border: 1px solid #0072EE;
    }
}

:deep(.van-tab) {
    flex-grow: 0;
    // margin-right: 12px;
}

:deep(.van-tabs__wrap) {
    display: flex;
    justify-content: center;
    height: unset !important;
}

:deep(.van-tabs__nav) {
    background: transparent !important;
}

:deep(.van-tab--grow) {
    padding: var(--van-padding-base);
}

:deep(.van-tabs__line) {
    display: none;
}

:deep(.van-dialog) {
    width: 80%;
    border-radius: 8px;
    top: 50%;
}

:deep(.van-dialog__header) {
    box-shadow: 0px 1px 10px 0px rgba(0, 16, 33, 0.3);
    color: #001021;
    padding: 20px;
    font-size: 26px;
    font-weight: 700;
}

:deep(.van-dialog__content) {
    min-height: 200px;
}

:deep(.van-dialog--round-button) {
    .van-dialog__confirm {
        border-radius: 8px;
        margin: auto;
        max-width: 250px;
        height: 56px;
        font-size: 22.5px;
    }

    .van-dialog__message {
        padding: 20px;
        word-break: break-all;
        text-align: left;
        font-size: 22.5px;
        line-height: 1.5;
        color: #001021;
    }
}
</style>