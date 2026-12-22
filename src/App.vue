<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
  <main>
    <header class="hero">
      <h1>ที่เที่ยวในจังหวัดน่าน</h1>
      <p>จัดทำโดย ปณชัย พ่วงขำ</p>
    </header>

    <div class="weave"></div>

    <div class="content">
      <ul class="places">
        <li>
          <img src="./assets/place-phumin.svg" alt="" />
          <span>วัดภูมินทร์</span>
        </li>
        <li>
          <img src="./assets/place-samer-dao.svg" alt="" />
          <span>ดอยเสมอดาว</span>
        </li>
        <li>
          <img src="./assets/place-bo-kluea.svg" alt="" />
          <span>บ่อเกลือ</span>
        </li>
      </ul>

      <PlaceCard />
    </div>
  </main>
</template>

<style scoped>
/* ส่วนหัว: ทิวเขาน่านยามเช้า */
.hero {
  min-height: clamp(340px, 56vh, 520px);
  padding: clamp(3rem, 9vh, 5.5rem) 1.25rem 11rem;
  text-align: center;
  color: #fff;
  background: #1d3557 url('./assets/nan-hills.svg') center bottom / cover no-repeat;
}

.hero h1 {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 6vw, 3.75rem);
  font-weight: 600;
  line-height: 1.4;
  text-wrap: balance;
}

.hero p {
  margin-top: 0.5rem;
  font-size: 1.125rem;
}

/* แถบลายน้ำไหล ผ้าทอเมืองน่าน */
.weave {
  height: 28px;
  background: var(--red)
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='56' height='28'%3E%3Cg fill='none' stroke-width='3'%3E%3Cpath stroke='%23f0c878' d='M0 19.5h7v-5h7v-5h7v-5h14v5h7v5h7v5h7'/%3E%3Cpath stroke='%23fff6e4' d='M0 26.5h14v-5h7v-5h14v5h7v5h14'/%3E%3C/g%3E%3C/svg%3E")
    center / 56px 28px repeat-x;
}

.content {
  max-width: 1080px;
  margin: 0 auto;
  padding: clamp(2rem, 6vw, 4rem) 1.25rem;
}

.places {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
  gap: 1.5rem;
  padding: 0;
  list-style: none;
}

.places li {
  overflow: hidden;
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 10px;
}

.places img {
  display: block;
  width: 100%;
  aspect-ratio: 8 / 5;
  object-fit: cover;
}

.places span {
  display: block;
  padding: 1rem 1.25rem 1.125rem;
  font-family: var(--font-heading);
  font-size: 1.375rem;
  font-weight: 600;
  color: var(--indigo);
}
</style>
