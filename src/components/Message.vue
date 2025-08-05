<template>
    <div>
        <div class="message-container">
            <p> {{ msg }} </p>
        </div>
    </div>
</template>

<script>
    export default {
        name: 'Message',
        props: {
            msg: String
        }
    }
</script>

<style scoped>

    .message-container {
        background-color: #CCE5FF;
        border: 3px solid #B8DAFF;
        border-radius: 5px;
        padding: 10px;
        max-width: 400px;
        margin: 30px auto;
    }

    .message-container p {
        color: #004085;
        font-size: 20px;
        text-align: center;
        margin: auto 0px;
    }

</style>