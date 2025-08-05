<template>
    <div>
        <Message :msg="msg" v-show="msg"/>
        <div>
            <form id="burger-form" @submit="createBurger">
                <div class="input-container">
                    <label for="nome">
                        Nome do cliente:
                    </label>
                    
                    <input type="text" id="nome" name="nome" v-model="nome" placeholder="Digite o seu nome">
                </div>

                <div class="input-container">
                    <label for="carne">
                        Escolha o pão:
                    </label>
                    
                    <select name="carne" id="carne" v-model="pao">
                        <option>
                            Selecione o seu pão    
                        </option>    

                        <option v-for="pao in paes" :key="pao.id" :value="pao.tipo"> 
                            {{ pao.tipo }}
                        </option>
                    </select>                    
                </div>

                <div class="input-container">
                    <label for="carne">
                        Escolha a carne do seu Burger:  
                    </label>
                    
                    <select name="carne" id="carne" v-model="carne" >
                        <option>
                            Selecione o tipo de carne
                        </option>    

                        <option v-for="carne in carnes" :key="carne.id" :value="carne.tipo"> 
                            {{ carne.tipo }}
                        </option>
                    </select>                    
                </div>

                <div id="opcionais-container" class="input-container">
                    <label id="opcionais-title" for="opcionais">
                        Selecione os opcionais:  
                    </label>
                    
                    <div class="checkbox-container" v-for="opcional in opcionaisdata" :key="opcional.id">
                        <input type="checkbox" name="opcionais" v-model="opcionais" :value="opcional.tipo">
                        <span> {{ opcional.tipo }} </span>
                    </div>                   
                </div>

                <div class="input-container">
                    <input type="submit" class="submit-btn" value="Criar meu Burger!">
                </div>
            </form>
        </div>
    </div>
</template>

<script>
import Message from '../components/Message.vue'

    export default {
        name: 'BurgerForm',
        components: {
            Message
        },
        data() {
            return {
                // Dados que vem do servidor
                paes: null,
                carnes: null,
                opcionaisdata: null,
                // Dados que são enviados, menos os opcionais porque pode ser mais de um
                nome: null,
                pao: null,
                carne: null,
                opcionais: [],
                msg: null
            }
        },
        methods: {
            async getIngredients() {

                const req = await fetch('http://localhost:3000/ingredientes');
                const data = await req.json();

                this.paes = data.paes;
                this.carnes = data.carnes;
                this.opcionaisdata = data.opcionais;

            },

            async createBurger(e) {

                e.preventDefault();

                const data = {
                    nome: this.nome,
                    carne: this.carne,
                    pao: this.pao,
                    opcionais: Array.from(this.opcionais),
                    status: 'Solicitado'
                }

                // Transformando o JSON em string (texto)
                const dataJson = JSON.stringify(data); 

                // Enviando a requisição
                const req = await fetch('http://localhost:3000/burgers', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: dataJson
                });

                // Recebendo a resposta da requisição (req)
                const res = await req.json();

                // Colocar uma mensagem de sistema
                this.msg = `Pedido Número ${res.id} realizado com sucesso!`;

                // Limpar mensagem na tela ('Componente de mensgem')
                setTimeout(() => this.msg = '', 3000);

                // Limpar os campos
                this.nome = '';
                this.carne = '';
                this.pao = '';
                this.opcionais = '';

            }
        },
        mounted() {
            this.getIngredients();

        }
    }
</script>

<style scoped>

    #burger-form {
        width: 400px;
        margin: 0 auto;
    }

    .input-container {
        display: flex;
        flex-direction: column;
        margin-bottom: 20px;
    }

    label {
        font-weight: bold;
        margin-bottom: 15px;
        color: #222;
        padding: 5px 10px;
        border-left: 4px solid #FCBA03;
    }

    input, select {
        padding: 5px 10px;
        width: 300px;
    }

    #opcionais-container {
        flex-direction: row;
        flex-wrap: wrap;
    }

    #opcionais-title {
        width: 100%;
    }

    .checkbox-container {
        display: flex;
        align-items: flex-start;
        width: 50%;
        margin-bottom: 20px;
    }

    .checkbox-container span,
    .checkbox-container input {
        width: auto;
    }

    .checkbox-container span {
        margin-left: 6px;
        font-weight: bold;
    }

    .submit-btn {
        background-color: #222;
        color: #FCBA03;
        font-weight: bold;
        border: 2px solid #222;
        padding: 10px;
        font-size: 16px;
        margin: 0 auto;
        cursor: pointer;
        transition: .5s;
    }

    .submit-btn:hover {
        background-color: transparent;
        color: #222;
    }

</style>