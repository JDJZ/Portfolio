<template>
  <div class="content">
    <h1 class="title">
      Hi, my name is <i>Zachary Richter</i>. I'm a freelanceR based in
      CALIFORNIA.
    </h1>

    <div class="img-desc">
      <img class="big-img" src="@/assets/ClayCup-1.jpg" />

      <div class="description">
        From stadium broadcast, to keynotes on corporate stages, I live for the
        adrenaline and precision of live production. My background bridges
        sports broadcasting and corporate AV, with experience across many
        different roles.
        <br /><br />
        Working on broadcasts like Thursday Night Football (Prime Video), the
        PGA Tour (ESPN+), and the FIFA World Cup with HBS, I thrive in
        high-pressure control room environments where precision is everything.
        <br /><br />
        As a TD, V1 for corporate live events and an FAA Part 107 licensed
        remote pilot, I bring a versatile skillset. I am continuously expanding
        my seat time behind production switchers.
      </div>
      <div class="row2">
        <div class="row2-img">
          <img class="bigger-img" src="@/assets/ClayCup-2.jpg" />
          <img class="bigger-img" src="@/assets/ClayCup-3.jpg" />
        </div>
        <div class="row2-desc">
          <p class="row2-img-desc">ClayCup Live Stream</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.content {
  margin-left: 2rem;
  margin-right: 2rem;
  display: grid;
  text-transform: uppercase;
}

.description {
  text-transform: none;
  flex-shrink: 1;
  flex-grow: 1;
  flex-basis: 50%;
}

.title {
  font-size: 4rem;
  margin-top: 0rem;
}

@media screen and (max-width: 720px) {
  .title {
    font-size: 2rem;
  }
}

@media screen and (max-width: 520px) {
  .content {
    margin: 0.5rem;
  }
}

.big-img {
  /* object-fit: cover; */
  /* width: 300px;
  height: 300px; */
  max-width: 100%;
  max-height: 100%;
}

.bigger-img {
  /* object-fit: cover; */
  max-width: 100%;

}

.img-desc {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  flex-direction: row;
  max-width: 100vw;
  gap: 10px; 
}

.row2 {
  width: stretch;
  flex-direction: row;
  align-items: baseline;
  justify-content: center;
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  max-width: 815px;
}

.row2-img-desc{
  text-align: center;
}

.row2-img{
display: flex;
gap: 15px;
flex-wrap: wrap;
align-items: center;
justify-content: center;
}


@media screen and (min-width: 720px) {

  .big-img {
    /* white-space: nowrap; */
    max-width: 300px;

  }
}

@media screen and (min-width: 720px) {

  .bigger-img
  {
  /* white-space: nowrap; */
  max-width: 400px;

}
}
</style>
