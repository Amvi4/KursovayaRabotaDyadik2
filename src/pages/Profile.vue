<script setup>
 import { createApp } from 'vue';
import itemsdop from './Cart.vue';
</script>

<template>
    <!-- личный кабинет -->
    <main class="cabinet">
        <h1>Личный кабинет</h1>
        <div class="cabinet-containers">
            <div class="cabinet-container">
                <h2>Профиль</h2>
                <div class="cab-info">
                    <img src="../images/profile.png" alt="" srcset="">
                    <div class="cab-info-texts">
                        <div class="cab-info-name">Amvi4</div>
                        <div class="cab-info-mail">agrostuden4ik@gmail.com</div>
                    </div>
                </div>
                <button class="cabinet-btn">Изменить</button>
            </div>
            <div class="cabinet-container">
                <h2>Корзина</h2>
                <div class="cab-info">
                    <div class="cab-info-texts">
                        <div class="cab-info-name">ligjioldrgjilrglwergn'kleglnkmegkmlgkml</div>
                    </div>
                </div>
                <RouterLink to="/cart" tag="button" class="cabinet-btn">Подробнее</RouterLink>
            </div>
            <div class="cabinet-container">
                <h2>История</h2>
                <div class="cab-info">
                    <div class="cab-info-texts">
                        <div class="cab-info-name">Заказ №732356567</div>
                        <div class="cab-info-name">Заказ №948237997</div>
                    </div>
                </div>
                <button class="cabinet-btn" >Подробнее</button>
            </div>
            <div class="cabinet-container">
                <h2>Адрес</h2>
                <div class="cab-info">
                    <div class="cab-info-texts">
                        <div class="cab-info-name">Ул. Пушина</div>
                        <div class="cab-info-name">Д. Колотушкина</div>
                    </div>
                </div>
                <button class="cabinet-btn">Изменить</button>
            </div>
        </div>
        
    </main>
</template>

<style>
    .cabinet{
        color: black;
        margin: 64px 0px;
    }
    .cabinet h1{
        padding: 30px 318px;
    }
    .cabinet-containers{
        padding: 30px 318px;
        display: flex;
        flex-wrap: wrap;
        gap: 30px 200px;
        align-items: center;
        justify-content: center;
    }
    .cabinet-container{
        padding: 20px;
        display: flex;
        flex-direction: column;
        gap: 20px;
        width: 331px;
        border: 2px solid black;
    }
    .cab-info{
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        gap: 30px;
    }
    .cab-info img{
        width: 80px;
        height: 80px;
    }
    .cab-info-texts{
        display: flex;
        flex-direction: column;

    }
    .cabinet-btn{
        border-radius: 8px;
        border: 1px solid transparent;
        padding: 0.6em 1.2em;
        font-size: 1em;
        font-weight: 500;
        font-family: inherit;
        background-color: #032807;
        cursor: pointer;
        transition: 0.25s;
        color: black;
        color: white;
        text-align: center;
    }
    .cabinet-btn:hover{
        color: black;
        background-color: #AEDE90;
    }
    .cab-info-mail{
        color: #838383;
    }
</style>