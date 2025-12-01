<script setup>
import { computed, ref } from 'vue';
// данные продукта
const items = [
  { title: 'Bianchi AQUILA L DURA ACE DI2 TEAM JUMBO 2021', price: 38484, from: '/src/images/country/italy.png', image: '/src/images/bicycle-bianchi.png', category: 'mountain', stock: 1 },
  { title: 'Trek Verve 2 Disc Lithium Grey HYBD 2022', price: 49300, from: '/src/images/country/usa.png', image: '/src/images/bicycle-trekVerve.png', category: 'city', stock: 1 },
  { title: 'Trek Marlin 7 Matte Nautical Navy Matte Anth ATB 29 2022', price: 15000, from: '/src/images/country/usa.png', image: '/src/images/bicycle-trekMarlin.png', category: '2podves', stock: 1 },
  { title: 'Look 977 BLACK FLUO YELLOW GREEN XT 2x11S ', price: 12434, from: '/src/images/country/switzerland.png', image: '/src/images/Look977.png', category: 'city', stock: 1 },
  { title: 'Trek Dual Sport 2 Mulsanne Hybd 2022', price: 85634, from: '/src/images/country/italy.png', image: '/src/images/trekDual.png', category: '2podves', stock: 1 },
  { title: 'Orbea ALMA H30 2021', price: 12419, from: '/src/images/country/france.png', image: '/src/images/OrbeaALMA.png', category: 'mountain', stock: 1 },
  { title: 'Trek Fx 3 Disc Dnister Black HYBD 2022', price: 64363, from: '/src/images/country/italy.png', image: '/src/images/trekFx.png', category: 'graviy', stock: 0 },
  { title: 'Scott Scale 700 RS 2016', price: 54322, from: '/src/images/country/france.png', image: '/src/images/scottScale.png', category: 'mountain', stock: 1 },
  { title: 'Look 979 BLACK FLUO YELLOW GREEN XT 2x11S ', price: 49399, from: '/src/images/country/italy.png', image: '/src/images/look979.png', category: 'mountain', stock: 1 },
  { title: 'Scott Scale 700 SL 2016', price: 84579, from: '/src/images/country/spain.png', image: '/src/images/scottScale2.png', category: 'mountain', stock: 1 },
  { title: 'Trek Marlin 4 Matte Anthracite ATB 29 2022', price: 34790, from: '/src/images/country/italy.png', image: '/src/images/trekMarlin2.png', category: 'graviy', stock: 0 },
  { title: 'Orbea RUDE 10 Черный 2022', price: 76589, from: '/src/images/country/spain.png', image: '/src/images/orbeaRUDE.png', category: 'mountain', stock: 1 },
  { title: 'Trek Marlin 5 Lithium Grey Chrome ATB 27.5 2022', price: 21000, from: '/src/images/country/usa.png', image: '/src/images/trekMarlin5.png', category: 'triatlon', stock: 1 },
  { title: 'Trek Marlin 4 Aloha ATB 27.5 2022', price: 23478, from: '/src/images/country/usa.png', image: '/src/images/trekMarlin4.png', category: 'triatlon', stock: 1 },
];

const activeCategory = ref('');

const filteredItems = computed(() => {
  if (!activeCategory.value) return items;
  return items.filter((item) => item.category === activeCategory.value);
});

function toggleCategory(cat) {
  activeCategory.value = activeCategory.value === cat ? '' : cat;
}
</script>

<template>
<!-- фльтры -->
    <main class="main-catalog">
        <h1>Каталог</h1>
    </main>

    <div class="catalog-filtres">
        <h2>Категории</h2>
        <div class="filter-forWhat">
        <label class="checkboxes">
        <input type="checkbox" name="for" @click="toggleCategory('triatlon')" />
        <p>Велосипеды для триатлона</p>
      </label>
      <label class="checkboxes">
        <input type="checkbox" name="for" @click="toggleCategory('mountain')" />
        <p>Горные велосипеды</p>
      </label>
      <label class="checkboxes">
        <input type="checkbox" name="for" @click="toggleCategory('city')" />
        <p>Городские велосипеды</p>
      </label>
      <label class="checkboxes">
        <input type="checkbox" name="for" @click="toggleCategory('graviy')" />
        <p>Гравийные велосипеды</p>
      </label>
      <label class="checkboxes">
        <input type="checkbox" name="for" @click="toggleCategory('2podves')" />
        <p>Двухподвесные велосипеды</p>
      </label>
      <label class="checkboxes">
            <input type="checkbox" name="for" @click="activeCategory='graviy'" id="checkbox-filter" />
            <p>Гравийные велосипеды</p>
            </label>
        </div>
    </div>
<!-- каталог -->
    <div class="new">
        <h2 class="h2">Каталог</h2>
        <div class="new-cards" :key="activeCategory">
            <article class="new-card" v-for="item in filteredItems" :key="item.title"><RouterLink to="/specifications">
                <div class="cont-card-imgs">
                    <div class="stocks">
                        <div  class="in-stock" v-if="item.stock === 1">В наличии</div>
                        <div class="no-in-stock" v-else>Распродано</div>
                    </div>
                    <img class="card-img" :src="item.from" alt="страна">
                    <img class="card-img-bicycle" :src="item.image" :alt="item.title">
                    
                </div>
                <div class="card-text">
                    <div class="item-name">{{ item.title }}</div>
                    <div class="item-price">{{ item.price }}₽</div>
                </div>
                </RouterLink>
                <RouterLink to="/pay"><button class="one-click">➤  В 1 клик</button></RouterLink>
            </article>
        </div>
    </div>

</template>

<style>
.catalog-filtres{
    height: 140px;
    padding: 10px 318px;
    display: flex;
    gap: 0px 180px;
    color: black;
    align-items: center;
    justify-content: space-between;
    background-color: #AEDE90;
}
.catalog-filtres h2{
    margin: 0;
    padding: 0;
}
.filter-forWhat{
    display: flex;
    flex-wrap: wrap;
    gap: 10px 40px;
}
.filter-forWhat input{
    margin: 0;
    padding: 0;
}
.checkboxes{
    width: 200px;
    height: 50px;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    font-size: 12px;
    
}
.main-catalog{
    padding: 78px 318px;
    background-image: url('../images/catalog.png');
}
.main-catalog h1{
    margin: 0px;
    padding: 0px;
}
p{
    color: black;
}
.card-img-bicycle{
    height: 255px;
    width: 255px;
}
</style>