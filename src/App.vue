<script setup>
import { ref } from 'vue'
import SkillIcon from './components/SkillIcon.vue'
import Icon from './components/Icon.vue'
import Keybinds from './components/Keybinds.vue'
import Description from './components/Description.vue'
import JSLogo from '../src/assets/JavaScript-logo.png';
import CSSLogo from '../src/assets/CSS-logo.svg';
import HTMLLogo from '../src/assets/HTML-logo.png';
import JavaLogo from '../src/assets/Java-logo.png';

// Reactive data for the selected skill
const selectedSkill = ref({
  iconName: 'JAVA',
  iconImage: JavaLogo,
  iconDescription: "An Object-oriented programming (OOP) language that runs on any device using the Java Virtual Machine (JVM)."
})

// Handle skill selection
function selectSkill(skillName, skillImage, skillDescription) {
  selectedSkill.value.iconName = skillName
  selectedSkill.value.iconImage = skillImage
  selectedSkill.value.iconDescription = skillDescription;
  } 

</script>
<template>
  <div class="nav-container">
    <Icon iconName="Other Projects" :iconImage="JSLogo"></Icon>
    <Icon iconName="Support" :iconImage="CSSLogo"></Icon>
    <Icon iconName="Github" :iconImage="JavaLogo"></Icon>
    <Icon iconName="Contact Us" :iconImage="CSSLogo"></Icon>
  </div>
  <div class="keybinds-container">
    <Keybinds class="spacing" iconName="Select" :iconImage="JSLogo"></Keybinds>
    <Keybinds class="spacing" iconName="Continue" :iconImage="HTMLLogo">
    </Keybinds>
    <Keybinds class="spacing" iconName="Back" :iconImage="CSSLogo"></Keybinds>
  </div>
  <div class="main-container">

    <div class="skill-container">
      <SkillIcon 
        iconName="SKILL: JAVA" 
        :iconImage="JavaLogo"
        @click="selectSkill('JAVA', JavaLogo, 'An Object-oriented programming (OOP) language that runs on any device using the Java Virtual Machine (JVM).')">
      </SkillIcon>
      <SkillIcon 
        iconName="SKILL: JAVASCRIPT" 
        :iconImage="JSLogo"
        @click="selectSkill('JAVASCRIPT', JSLogo, 'A flexible scripting language for the web used extensively in both client-side and server-side.')">
      </SkillIcon>
      <SkillIcon 
        iconName="SKILL: CSS" 
        :iconImage="CSSLogo"
        @click="selectSkill('CSS', CSSLogo, 'A styling sheet language used for customizing elements of a document, typically produced by HTML.')">
      </SkillIcon>
      <SkillIcon 
        iconName="SKILL: HTML" 
        :iconImage="HTMLLogo"
        @click="selectSkill('HTML', HTMLLogo, 'A markup language for creating the structure of a document through elements.')">
      </SkillIcon>
    </div>

    <div class="description-container">
      <SkillIcon :iconName="selectedSkill.iconName" :iconImage="selectedSkill.iconImage"></SkillIcon>
      <Description id="description"
        :iconDescription="selectedSkill.iconDescription">
    </Description>
    </div>
    <div class="stats-container"></div>

  </div>
</template>

<style scoped>


.main-container {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  margin-right: 10vw;
  margin-left: 10vw;
  margin-top: 25vh;
  margin-bottom: 25vh;
  justify-content: space-around;
  flex-wrap: nowrap;
  width: 80vw;
}

.skill-container {
  padding-left: 100px;
  padding-right: 15px;
  padding-top: 15px;
  padding-bottom: 15px;
  max-width: 280px;
  height: 300px;
  border: 2px solid #DFF8EB;
  /*position: relative;
  top: 15rem;
  left: 7rem;*/
  display: flex;
  flex-wrap: wrap;
  flex-direction: column;
  align-content: stretch;
  justify-content: space-between;
}

.description-container {
  width: 280px;
  height: 300px;
  border: 2px solid #DFF8EB;
  padding: 0.7em;
  /*position: relative;
    top: 15rem;
  left: 15rem;*/
}

#description {
  border-top: 2px solid #DFF8EB;
  margin-top: 0.7em;
}

.stats-container {
  width: 280px;
  height: 300px;
  border: 2px solid #DFF8EB;

  /*position: relative;
    top: 15rem;
  left: 15rem;*/
}

.nav-container {
  display: flex;
  flex-direction: column;
  border: solid 2px #DFF8EB;
  height: 100vh;
  width: 70px;
  padding-top: 8em;
  padding-right: 1em;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  flex-wrap: wrap;
  align-content: space-around;
  align-items: center;
}

.keybinds-container {
  display: flex;
  flex-direction: row;
  border: solid 2px #DFF8EB;
  height: 70px;
  width: 100vw;
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  flex-wrap: wrap;
  align-content: space-around;
  align-items: center;
  overflow: hidden;
}

.spacing {
  margin-right: 20px;
}

img {
  width: 100%;
  height: 100%;
}

/*.skill-container {
  background-color: #111112;
  border: solid 4px #DFF8EB;
  padding-top: 20px;
  padding-left: 20px;
  padding-right: 20px;
}*/
</style>
