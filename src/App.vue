<script setup>
import DayDropdown from "./components/DayDropdown.vue";

const timetable = [
  {
    day: "Monday",
    subjects: [
      "8:00 - 10:00 : DGV",
      "10:00 - 10:30 : BREAK",
      "10:30 - 11:40 : MATH",
      "11:40 - 12:20 : FRA",
      "12:20 - 1:45 : LUNCH",
      "1:45 - 3:10 : DGV",
      "3:10 - 3:30 : BREAK",
      "3:30 - 4:50 : PHY",
    ],
  },

  {
    day: "Tuesday",
    subjects: [
      "8:00 - 10:00 : DJS",
      "10:00 - 10:30 : BREAK",
      "10:30 - 11:40 : UI/UX",
      "11:40 - 12:20 : VC",
      "12:20 - 1:45 : LUNCH",
      "1:45 - 3:10 : GD",
      "3:10 - 3:30 : BREAK",
      "3:30 - 4:50 : PHY",
    ],
  },

  {
    day: "Wednesday",
    subjects: [
      "8:00 - 10:00 : MATH",
      "10:00 - 10:30 : BREAK",
      "10:30 - 11:40 : DGV",
      "11:40 - 12:20 : FRA",
      "12:20 - 1:45 : LUNCH",
      "1:45 - 3:10 : UI/UX",
      "3:10 - 3:30 : BREAK",
      "3:30 - 4:50 : VC",
    ],
  },

  {
    day: "Thursday",
    subjects: [
      "8:00 - 10:00 : GD",
      "10:00 - 10:30 : BREAK",
      "10:30 - 11:40 : PHY",
      "11:40 - 12:20 : MATH",
      "12:20 - 1:45 : LUNCH",
      "1:45 - 3:10 : DJS",
      "3:10 - 3:30 : BREAK",
      "3:30 - 4:50 : FRA",
    ],
  },

  {
    day: "Friday",
    subjects: [
      "8:00 - 10:00 : UI/UX",
      "10:00 - 10:30 : BREAK",
      "10:30 - 11:40 : VC",
      "11:40 - 12:20 : GD",
      "12:20 - 1:45 : LUNCH",
      "1:45 - 3:10 : PHY",
      "3:10 - 3:30 : BREAK",
      "3:30 - 4:50 : DGV",
    ],
  },
];
</script>

<template>
  <div class="container">
    <h1>OUR CLASS TIMETABLE</h1>

    <DayDropdown
      v-for="item in timetable"
      :key="item.day"
      :day="item.day"
      :subjects="item.subjects"
    />
  </div>
</template>
