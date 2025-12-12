<script setup>
import { onMounted } from 'vue'
import { ref } from 'vue'

const rowsLoaded = ref(false);
const rows = ref([]);
const errorMessage = ref("");

async function getRows() {
    try {
        const res = await fetch("https://cs.csub.edu/~slara/3390/Project3/backend/getLeaderboard.php");
        if(!res.ok) {
            throw new Error("Server returned status " + res.status);
        }
        const data = await res.json();

        if (data.Error === true) {
            errorMessage.value = data.Message;
            return;
        }
        rows.value = data;
        rowsLoaded.value = true;
        return;
    } catch (error) {
        errorMessage.value = error.message;
        rowsLoaded.value = false;
    }
}

onMounted(() => {
    getRows();
})

</script>

<template>
    <header>
        <img id="gameTitle" src="../assets/images/gameTitle.PNG" alt="Muscle Mystery Logo">
    </header>
    <div id="container">
        <h2 id="leaderboard-header">Leaderboard</h2>
        <div id="leaderboard" v-if="rowsLoaded">
            <table id="leaderboard-table">
                <thead>
                    <tr id="columns">
                        <th class="tableColumn-header">Place</th>
                        <th class="tableColumn-header">Name</th>
                        <th class="tableColumn-header">Score</th>
                        <th class="tableColumn-header" colspan="2">Playtime</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="u, index in rows" id="row">
                        <td :id="'id-' + (index + 1)"> {{ index + 1 }}</td>
                        <td> {{ u.username }}</td>
                        <td> {{ u.points }}</td>
                        <td> {{ u.time }} seconds </td>
                    </tr>
                </tbody>
            </table>
        </div>
        <div v-else>
            <p> Error: {{ errorMessage }}</p>
        </div>
    </div>
</template>

<style scoped src="../assets/leaderboard.css"></style>