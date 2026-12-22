<template>
  <section class="card">
    <img src="../assets/place-phu-kha.svg" alt="" />
    <p><span>แนะนำ:</span> อุทยานแห่งชาติดอยภูคา</p>
  </section>
</template>

<style scoped>
.card {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  align-items: center;
  overflow: hidden;
  margin-top: 1.5rem;
  color: #fff;
  background: var(--indigo);
  border-radius: 10px;
}

.card img {
  display: block;
  width: 100%;
  height: 100%;
  max-height: 280px;
  object-fit: cover;
}

.card p {
  padding: 1.75rem clamp(1.25rem, 4vw, 2.5rem);
  font-family: var(--font-heading);
  font-size: clamp(1.5rem, 3.4vw, 2rem);
  font-weight: 600;
  line-height: 1.5;
  text-wrap: balance;
}

.card span {
  display: block;
  font-family: var(--font-body);
  font-size: 1.125rem;
  font-weight: 500;
  color: #f0c878;
}
</style>
