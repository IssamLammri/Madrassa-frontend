<template>
  <main class="survey-public" :style="backgroundStyle" lang="fr">
    <div class="survey-public__shell">
      <header class="survey-public__brand">CCIB38 <span>·</span> Espace familles</header>
      <section v-if="loading" class="survey-public__state" aria-live="polite"><span class="survey-spinner"></span><p>Chargement de l’enquête…</p></section>
      <section v-else-if="error" class="survey-public__state survey-public__state--error"><div class="survey-state-icon">!</div><h1>{{ errorTitle }}</h1><p>{{ error }}</p></section>
      <form v-else-if="!sent" class="survey-public__card" @submit.prevent="submit">
        <p class="survey-public__eyebrow">Votre avis compte</p>
        <h1>{{ survey.title }}</h1>
        <p v-if="survey.headerText" class="survey-public__intro">{{ survey.headerText }}</p>
        <p v-if="survey.introText" class="survey-public__note">{{ survey.introText }}</p>
        <div v-for="(question, index) in questions" :key="question.id" class="survey-field">
          <fieldset v-if="question.type === 'scale'" class="survey-scale">
            <legend>
              <span>{{ index + 1 }}. {{ question.label }}<b v-if="question.required">*</b></span>
              <small v-if="question.required">Réponse obligatoire</small>
            </legend>
            <div class="survey-choice-grid">
              <label v-for="option in question.options" :key="option.value" class="survey-choice">
                <input v-model="answers[question.id]" type="radio" :name="`question-${question.id}`" :value="option.value" :required="question.required">
                <span class="survey-scale-choice"><strong>{{ option.value }}</strong> · {{ option.label }}</span>
              </label>
            </div>
          </fieldset>
          <template v-else>
            <label :for="`question-${question.id}`">
              <span>{{ index + 1 }}. {{ question.label }}<b v-if="question.required">*</b></span>
              <small v-if="question.required">Réponse obligatoire</small>
            </label>
            <textarea v-if="question.type === 'long_text'" :id="`question-${question.id}`" v-model="answers[question.id]" rows="4" placeholder="Votre réponse…"></textarea>
            <input v-else-if="['short_text','number'].includes(question.type)" :id="`question-${question.id}`" v-model="answers[question.id]" :type="question.type === 'number' ? 'number' : 'text'" placeholder="Votre réponse…">
            <div v-else-if="question.type === 'yes_no'" class="survey-choice-grid">
              <label v-for="value in ['Oui','Non']" :key="value" class="survey-choice">
                <input v-model="answers[question.id]" type="radio" :name="`question-${question.id}`" :value="value">
                <span>{{ value }}</span>
              </label>
            </div>
            <div v-else class="survey-choice-grid">
              <label v-for="option in question.options" :key="option" class="survey-choice">
                <input v-if="question.type === 'single_choice'" v-model="answers[question.id]" type="radio" :name="`question-${question.id}`" :value="option">
                <input v-else v-model="answers[question.id]" type="checkbox" :value="option">
                <span>{{ option }}</span>
              </label>
            </div>
          </template>
        </div>
        <div class="survey-public__actions">
          <span><b>*</b> Champs obligatoires</span>
          <button class="survey-submit" type="submit" :disabled="submitting">{{ submitting ? 'Envoi…' : 'Envoyer mes réponses' }} <span aria-hidden="true">→</span></button>
        </div>
      </form>
      <section v-else class="survey-public__state survey-public__state--success"><div class="survey-state-icon">✓</div><h1>Merci pour votre réponse</h1><p>Votre contribution a bien été enregistrée. Elle nous aidera à améliorer l’accueil des familles.</p></section>
      <footer class="survey-public__footer">Une enquête proposée par le Centre culturel Ibn Badis</footer>
    </div>
  </main>
</template>

<script setup>
import axios from 'axios'
import { computed, reactive, ref } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const apiHost = (import.meta.env.VITE_API_HOST || 'https://ecole.ccib38.fr').replace(/\/$/, '')
const loading = ref(true)
const submitting = ref(false)
const sent = ref(false)
const error = ref('')
const survey = ref({})
const questions = ref([])
const answers = reactive({})
const errorTitle = computed(() => error.value.includes('déjà') ? 'Réponse déjà enregistrée' : 'Enquête indisponible')
const backgroundStyle = computed(() => survey.value.backgroundImage ? { backgroundImage: `linear-gradient(#123f3566,#123f3566),url(${survey.value.backgroundImage})` } : {})
const endpoint = () => `${apiHost}/api/public/enquetes/${encodeURIComponent(route.params.slug)}/${encodeURIComponent(route.params.token_parent)}`

async function load() {
  try {
    const { data } = await axios.get(endpoint(), { headers: { Accept: 'application/json' }, withCredentials: false })
    survey.value = data.survey
    questions.value = data.questions || []
    for (const question of questions.value) {
      switch (question.type) {
        case 'multiple_choice':
          answers[question.id] = []
          break
        case 'scale':
          answers[question.id] = null
          break
        default:
          answers[question.id] = ''
      }
    }
  } catch (e) {
    error.value = e.response?.data?.message || 'Vérifiez le lien reçu par e-mail ou demandez un nouveau lien à l’équipe du CCIB38.'
  } finally {
    loading.value = false
  }
}
async function submit() {
  submitting.value = true; error.value = ''
  try { await axios.post(endpoint(), { answers }, { headers: { Accept: 'application/json', 'Content-Type': 'application/json' }, withCredentials: false }); sent.value = true } catch (e) { error.value = e.response?.data?.message || 'Impossible d’enregistrer votre réponse pour le moment.' } finally { submitting.value = false }
}
load()
</script>

<style scoped>
.survey-public{min-height:100svh;padding:34px 18px;background:#dfeae3 center/cover no-repeat;color:#173b32}.survey-public__shell{max-width:760px;margin:auto}.survey-public__brand{margin-bottom:28px;color:#fff;font-size:12px;font-weight:600;letter-spacing:.04em;text-shadow:0 1px 5px #123f3566}.survey-public__brand span{padding:0 5px}.survey-public__card,.survey-public__state{padding:36px;border-radius:22px;background:#fff;box-shadow:0 18px 45px #123f3517}.survey-public__eyebrow{margin:0 0 12px;color:#56806f;font-size:12px;font-weight:700;text-transform:uppercase;letter-spacing:.08em}.survey-public__card h1,.survey-public__state h1{margin:0 0 18px;font-size:clamp(28px,5vw,42px);line-height:1.08;letter-spacing:-.04em}.survey-public__intro{margin:0;color:#3d5b50;font-size:16px;line-height:1.7;white-space:pre-line}.survey-public__note{margin:22px 0;padding:14px 16px;border-radius:10px;background:#f0f6f1;color:#4f6b60;font-size:13px;line-height:1.6;white-space:pre-line}.survey-field{margin-top:30px}.survey-field>label{display:flex;align-items:flex-start;justify-content:space-between;gap:12px;margin-bottom:10px;color:#173b32;font-size:14px;font-weight:700}.survey-field>label span{line-height:1.5}.survey-field b,.survey-public__actions b{margin-left:3px;color:#b24752}.survey-field small{color:#789087;font-size:11px;font-weight:400}.survey-field input[type=text],.survey-field input[type=number],.survey-field textarea{width:100%;border:1px solid #d5e0d8;border-radius:10px;padding:13px 14px;outline:0;background:#fff;color:#173b32;font:inherit;font-size:14px;transition:border-color .15s,box-shadow .15s}.survey-field textarea{resize:vertical}.survey-field input:focus,.survey-field textarea:focus{border-color:#39755c;box-shadow:0 0 0 3px #39755c1c}.survey-choice-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.survey-choice{position:relative;display:flex;align-items:center;gap:10px;min-height:48px;padding:12px 14px;border:1px solid #d5e0d8;border-radius:10px;color:#33594b;font-size:13px;font-weight:500;cursor:pointer}.survey-choice:has(input:checked){border-color:#39755c;background:#f0f6f1;color:#173b32}.survey-choice input{accent-color:#39755c}.survey-public__actions{display:flex;align-items:center;justify-content:space-between;gap:16px;margin-top:34px;padding-top:22px;border-top:1px solid #e5ece7;color:#789087;font-size:11px}.survey-submit{display:inline-flex;align-items:center;gap:10px;min-height:46px;padding:12px 18px;border:0;border-radius:10px;background:#39755c;color:#fff;font:inherit;font-size:13px;font-weight:700;cursor:pointer}.survey-submit:disabled{opacity:.55}.survey-submit span{font-size:18px}.survey-public__state{text-align:center}.survey-public__state p{margin:0 auto;max-width:48ch;color:#5a7267;font-size:14px;line-height:1.7}.survey-state-icon{display:grid;place-items:center;width:52px;height:52px;margin:0 auto 18px;border-radius:50%;background:#e8f3eb;color:#39755c;font-size:23px;font-weight:700}.survey-public__state--error .survey-state-icon{background:#fcf1f0;color:#b24752}.survey-public__footer{margin-top:22px;color:#fff;text-align:center;text-shadow:0 1px 5px #123f3566;font-size:11px}@media(max-width:600px){.survey-public{padding:20px 12px}.survey-public__card,.survey-public__state{padding:24px 20px;border-radius:17px}.survey-public__actions{align-items:stretch;flex-direction:column}.survey-submit{width:100%;justify-content:center}.survey-choice-grid{grid-template-columns:1fr}}

.survey-scale {
  min-width: 0;
  margin: 0;
  padding: 0;
  border: 0;
}

.survey-scale legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: 4px 12px;
  width: 100%;
  margin-bottom: 10px;
  padding: 0;
  color: #173b32;
  font-size: 14px;
  font-weight: 700;
  line-height: 1.5;
}

.survey-scale .survey-choice input {
  flex: none;
}

.survey-scale .survey-choice:has(input:focus-visible) {
  outline: 2px solid #39755c;
  outline-offset: 2px;
}

.survey-scale-choice {
  overflow-wrap: anywhere;
}
</style>
