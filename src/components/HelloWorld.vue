<script setup>
import { reactive, ref, computed } from 'vue';

const formState = reactive({
  incidentOwner: '',
  suspects: [{
    name: '',
    csn: '',
    dna: '',
    leoPrision: '',
    aprehensionList: []
  }],
  startLocation: '',
  endLocation: '',
  unit: '',
  narrative: ''
})

// Computed property to build the formatted report string
const reportText = computed(() => {
  let text = `Oficial Responsável: ${formState.incidentOwner || '[OFICIAL_RESP]'}\n`

  if (formState.suspects.length > 0) {
    text += `\nSuspeitos:\n`

    formState.suspects.forEach((suspect, index) => {
      text += `\nSuspeito ${index + 1}:\n`
      text += `${suspect.name || '[NOME_SUS]'} - ${suspect.csn || '[CSN]'}`
      if (suspect.dna && suspect.dna.trim()) {
        text += ` - | DNA: ${suspect.dna}`
      }
      text += ` | ${suspect.leoPrision || '[OFICIAL_PRISAO]'}\n`

      text += `\nApreensões:\n`

      suspect.aprehensionList.forEach((item) => {
        text += `${item.itemQuantity || '[QTD]'}x ${item.itemName || '[ITEM]'}\n`
      })


      if (formState.suspects.every(s => s.aprehensionList.length === 0)) {
        text += `[LISTA_APREENSOES]\n`
      }
    })
  }


  text += `\nLocal do Início: ${formState.startLocation || '[LOCAL_INICIO]'}\n\n`
  text += `Local do Fim: ${formState.endLocation || '[LOCAL_FIM]'}\n\n`
  text += `Narrativa:\n${formState.narrative || '[NARRATIVA]'}\n\n`
  text += `Relato da Unidade: ${formState.unit || '[RESP]'}`

  return text
})

function addSuspect() {
  formState.suspects.push({
    name: '',
    csn: '',
    dna: '',
    leoPrision: '',
    aprehensionList: []
  })
}

function removeSuspect(id) {
  formState.suspects.splice(id, 1)
}

function addAprehension(id) {
  formState.suspects[id].aprehensionList.push({
    itemQuantity: 0,
    itemName: ''
  })
}

function removeAprehension(suspectIndex, aprehensionIndex) {
  formState.suspects[suspectIndex].aprehensionList.splice(aprehensionIndex, 1)
}

function submitForm() {
  console.log('Form data: ', formState)
}

</script>

<template>
  <div class="w-full p-5 grid grid-cols-12">
    <!-- Form -->
    <div class="col-span-12 md:col-span-8 p-2">
      <form @submit.prevent="submitForm" class="flex flex-col gap-2">
        <!-- Dados base -->
        <div class="card bg-base-300 rounded-box p-4 grid grid-cols-3 gap-2">
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">Oficial Responsável do Incidente</span>
            </div>
            <input v-model="formState.incidentOwner" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">Local do Início</span>
            </div>
            <input v-model="formState.startLocation" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">Local do Fim</span>
            </div>
            <input v-model="formState.endLocation" class="input w-full" type="text">
          </label>
        </div>

        <!-- Suspeitos -->
        <div class="card bg-base-300 rounded-box p-4 flex flex-col col-span-6">
          <button @click="addSuspect()" type="button" class="btn btn-soft btn-info">Adicionar Suspeito</button>
        </div>
        <div v-for="(suspect, index) in formState.suspects"
          class="card bg-base-300 rounded-box p-4 grid grid-cols-6 gap-2">
          <h1 class="text-center text-xl font-bold col-span-6">Suspeito {{ index + 1 }}</h1>
          <label class="form-control flex flex-col col-span-2">
            <div class="label">
              <span class="label-text">Nome do Suspeito</span>
            </div>
            <input v-model="suspect.name" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">CSN</span>
            </div>
            <input v-model="suspect.csn" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">DNA</span>
            </div>
            <input v-model="suspect.dna" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-2">
            <div class="label">
              <span class="label-text">Oficial Responsavel pela prisão</span>
            </div>
            <input v-model="suspect.leoPrision" class="input w-full" type="text">
          </label>
          <!-- Apreensões -->
          <div class="divider col-span-6">Apreensões Suspeito {{ index + 1 }}</div>
          <div class="flex flex-col -mt-7 col-span-6">
            <div class="label">
              <span class="label-text invisible">.</span>
            </div>
            <button @click="addAprehension(index)" type="button" class="btn btn-soft btn-info">Adicionar Item</button>
          </div>
          <div v-for="(aprehension, aprehensionIndex) in suspect.aprehensionList" :key="aprehensionIndex"
            class="col-span-6 grid grid-cols-5 gap-2">
            <label class="form-control flex flex-col col-span-1">
              <div class="label">
                <span class="label-text">Quantidade</span>
              </div>
              <input v-model="aprehension.itemQuantity" class="input w-full" type="text">
            </label>
            <label class="form-control flex flex-col col-span-3">
              <div class="label">
                <span class="label-text">Item</span>
              </div>
              <input v-model="aprehension.itemName" class="input w-full" type="text">
            </label>
            <div class="flex flex-col col-span-1">
              <div class="label">
                <span class="label-text invisible">.</span>
              </div>
              <button @click="removeAprehension(index, aprehensionIndex)" type="button"
                class="btn btn-soft btn-error">Remover
                Item</button>
            </div>
          </div>
          <div class="divider col-span-6"></div>
          <div class="card bg-base-300 rounded-box flex flex-col col-span-6">
            <button @click="removeSuspect(index)" type="button" class="btn btn-soft btn-error">Remover Suspeito {{ index
              + 1 }}</button>
          </div>
        </div>
        <!-- Narrativa -->
        <div class="card bg-base-300 rounded-box p-4 grid grid-cols-1 gap-2">
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">Unidade</span>
            </div>
            <input v-model="formState.unit" class="input w-full" type="text">
          </label>
          <label class="form-control flex flex-col col-span-1">
            <div class="label">
              <span class="label-text">Narrativa</span>
            </div>
            <textarea v-model="formState.narrative" class="textarea h-40 w-full" type="text"></textarea>
          </label>
        </div>
      </form>
    </div>
    <!-- Incident Text -->
    <div class="col-span-12 md:col-span-4 w-full card bg-base-300 rounded-box p-4 ">
      <div class="whitespace-pre-line text-sm font-mono bg-base-100 p-4 rounded border overflow-auto h-full">
        {{ reportText }}
      </div>
    </div>
  </div>
</template>

<!-- 
Preencha os dados do formulário abaixo substituindo as informações entre colchetes pelas informações abaixo e na área de narrativa, criar um resumo da ocorrencia conforme explicada abaixo

[OFICIAL_RESP] =
[NOME_SUS] =
[CSN] =
[DNA] (se for igual a nulo, apagar a informação DNA do formulário) =
[OFICIAL_PRISAO] =
[LOCAL_INICIO] =
[LOCAL_FIM] =
[LISTA_APREENSOES] =
[NARRATIVA] (Adicionar um resumo de 3 a 5 paragrafos a partir do que for citado) =


Oficial Responsável: [OFICIAL_RESP]

Suspeitos:

[NOME_SUS] - [CSN] - | DNA: [DNA] | [OFICIAL_PRISAO]

Apreensões:
[LISTA_APREENSOES]

Local do Início: [LOCAL_INICIO]

Local do Fim: [LOCAL_FIM]

Narrativa:
[NARRATIVA]

Relato da Unidade: [RESP]
-->