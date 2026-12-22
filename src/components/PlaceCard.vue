<template>
  <section class="card">
    <!-- ชั้นที่ 1: รูปถ่ายเต็มใบ -->
    <img
      class="photo"
      src="../assets/doi-phu-kha.webp"
      alt="ทะเลหมอกยามเช้าเหนือแนวเขาในอุทยานแห่งชาติดอยภูคา"
    />

    <!-- ชั้นที่ 2: ชื่อตัวใหญ่ (ของตกแต่ง) -->
    <div class="name" aria-hidden="true">ดอยภูคา</div>

    <!-- ชั้นที่ 3: รูปเดิม แต่ตัดเหลือแค่สันเขา เอามาบังชื่อให้ดูมีมิติ -->
    <img class="photo ridge" src="../assets/doi-phu-kha.webp" alt="" />

    <!-- ชั้นที่ 4: ข้อความ -->
    <p>แนะนำ: อุทยานแห่งชาติดอยภูคา</p>

    <div class="caption">
      ทะเลหมอกยามเช้า จากจุดชมวิว 1715<br />
      <small>
        ภาพ
        <a href="https://commons.wikimedia.org/wiki/File:หมอกดอยภูคา.jpg">วราชัย เคร่งวิรัตน์</a>
        (<a href="https://creativecommons.org/licenses/by-sa/4.0/deed.th">CC BY-SA 4.0</a>,
        ครอปภาพ)
      </small>
    </div>
  </section>
</template>

<style scoped>
/* cqw = 1% ของความกว้างการ์ด ตัวหนังสือจึงย่อ-ขยายตามรูปพอดีทุกขนาดจอ */
.card {
  --focus: 50% 50%;

  position: relative;
  container-type: inline-size;
  overflow: clip;
  aspect-ratio: 3 / 2;
  margin-top: 1.5rem;
  color: #fffaf2;
  background: #4d6480;
  border-radius: 10px;
}

.photo {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: var(--focus);
}

.ridge {
  mask: url('../assets/doi-phu-kha-ridge.webp') var(--focus) / cover no-repeat;
}

.name {
  position: absolute;
  top: 21.9cqw;
  left: 3.8cqw;
  font-family: var(--font-heading);
  font-size: 25cqw;
  font-weight: 600;
  line-height: 1;
  white-space: nowrap;
  text-shadow: 0 0 6cqw rgb(22 40 68 / 0.45);
}

.card p {
  position: absolute;
  top: 21cqw;
  left: 5cqw;
  font-family: var(--font-heading);
  font-size: 3.1cqw;
  font-weight: 600;
  line-height: 1;
}

.caption {
  position: absolute;
  bottom: 3.5cqw;
  left: 5cqw;
  font-size: 1.0625rem;
  line-height: 1.6;
}

.caption small {
  font-size: 0.8125rem;
  opacity: 0.85;
}

.caption a {
  color: inherit;
}

/* มือถือ: เปลี่ยนเป็นรูปแนวตั้ง */
@media (max-width: 599px) {
  .card {
    --focus: 45% 50%;

    aspect-ratio: 4 / 5;
  }

  .name {
    top: 57.8cqw;
  }

  .card p {
    top: 53.4cqw;
    font-size: 5.4cqw;
  }

  .caption {
    bottom: 5cqw;
    font-size: 1rem;
  }
}

/* เลื่อนจอมาถึงแล้วชื่อค่อยๆ ลอยขึ้นจากหลังสันเขา */
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .name {
      animation: rise linear both;
      animation-timeline: view();
      animation-range: entry 25% entry 85%;
    }
  }
}

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(40%);
  }

  40% {
    opacity: 1;
  }
}
</style>
