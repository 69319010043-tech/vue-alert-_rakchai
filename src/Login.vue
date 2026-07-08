<template>
    <div class="main-wrapper">
        <h1>สมัครสมาชิก</h1>
        <form @submit="alert_data">
            <div class="form-group">
                <label>ชื่อ:</label>
                <input type="text" v-model="name_box" placeholder="กรอกชื่อ"/>
                <div class="form-group">
                <label>นามสกุล</label>
                <input type="text" v-model="lname_box" placeholder="กรอกนามสกุล">
                </div>
                <div class="from-group">
                    <button type="submit">SUBMIT</button>
                </div>
            </div>
        </form>

    </div>
</template>

<script setup>
import { ref } from 'vue';
const name_box = ref ('')
const lname_box = ref('')
const alert_data = () => {
    alert("ยินดีต้อนรับ คุณ"+name_box.value+" "+lname_box.value);
}
</script>

<style scoped>
.main-wrapper{
    width: 1200px;
    padding: 20px auto;
    background-color: mediumseagreen;
    margin: 50px;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.85);
    font-family: sans-serif;
}
h1{
    font-size: larger;
    color: burlywood;
}
.from-group{
    margin-bottom: 15px;
}
</style>
