<script setup>
import { ref } from 'vue';
const count = ref(0); 
const step = ref(1);
const previousCount = ref(null);
const MIN = 0;
const MAX = 100;
function updateCount(newValue) {
    previousCount.value = count.value;
    count.value = newValue;
}

function increment() {
    if (count.value + step.value <= MAX) {
        updateCount(count.value + step.value);
    } else {
        updateCount(MAX);
    }
}

function decrement() {
    if (count.value - step.value >= MIN) {
        updateCount(count.value - step.value);
    } else {
        updateCount(MIN);
    }
}

function reset() {
    updateCount(0); 
}

function undo() {
    if (previousCount.value !== null) {
        const temp = count.value;
        count.value = previousCount.value;
        previousCount.value = null;
    }
}
</script>

<template>
    <div class="container">
        <div class="card">
            <h1>Counter App</h1>
            <p>Click buttons to change the number.</p>
            
            <div class="count">{{ count }}</div>

            <div class="row">
                <button class="btn inc" @click="increment">+ Increase</button>
                
                <button 
                    class="btn dec" 
                    @click="decrement" 
                    :disabled="count <= MIN"
                >
                    - Decrease
                </button>
            </div>

            <div class="row">
                <button class="btn reset" @click="reset">Reset</button>
                
                <button 
                    class="btn undo" 
                    @click="undo" 
                    :disabled="previousCount === null"
                >
                    Undo
                </button>
            </div>

            <div class="hint">
                Step: <input type="number" min="1" v-model.number="step"/>
            </div>
        </div>
    </div>
</template>

<style scoped>
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 50vh;
}

.card {
    width: min(480px, 92vw);
    background-color: white;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
    text-align: center;
}

h1{
    margin: 0 0 6px;
    text-align: center;
    font-size: 36px;
}


.count {
    font-size: 4rem;
    font-weight: bold;
    margin: 1.5rem 0;
    color: #333;
}

.row {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 10px;
}

.btn {
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 1rem;
    transition: opacity 0.2s;
}

.btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    background-color: #ccc !important;
}

/* สีปุ่มเลียนแบบ Screenshot */
.inc {
    background-color: #d1ecf1;
    color: #0c5460;
}

.dec {
    background-color: #f8d7da;
    color: #721c24;
}

.reset {
    background-color: #e2e3e5;
    color: #383d41;
    width: 100px;
}

.undo {
    background-color: #fff3cd;
    color: #856404;
    width: 100px;
}

.hint {
    margin-top: 20px;
    color: #666;
}

input {
    padding: 5px;
    border: 1px solid #ccc;
    border-radius: 4px;
    width: 60px;
    text-align: center;
}
</style>