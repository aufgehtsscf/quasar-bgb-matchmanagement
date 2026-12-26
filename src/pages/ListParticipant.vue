<template>
  <q-page>
    <div class="q-pa-md participant-control-rail">
      <q-btn-dropdown
        split
        color="primary"
        push
        glossy
        no-caps
        icon="sports_volleyball"
        label="Spiel auswählen">

        <q-list>
            <q-item
              v-for="(match, i) in activeMatchObject"
              :key="i"
              clickable
              v-close-popup
              @click="onMatchClick(match.matchId, match.homeTeam, match.awayTeam, match.matchName, match.doorOpeningtime, match.annotations, match.date, i)"
              :class="getColorClass(match.homeTeam, match.awayTeam)"
            >
            <q-item-section>
              <q-item-label>{{ match.matchName }}</q-item-label>
              <q-item-label caption>{{ match.date }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-btn-dropdown>
    </div>

    <div class="deck-container-wrapper participant-deck-rail">
      <!-- Dot indicator -->
      <div class="card-counter-dots">
        <span
          v-for="(match, i) in activeMatchObject"
          :key="i"
          :class="{ active: i === currentIndex }"
        ></span>
      </div>

      <div class="deck-container">
        <div
          v-for="(match, i) in activeMatchObject"
          :key="match.matchId"
          class="card-wrapper"
          :style="getCardStyle(i)"
          v-touch-pan.horizontal.mouse="i === currentIndex ? onPan : null"
        >
          <q-card
            class="my-card full-height"
            :class="getColorClass(match.homeTeam, match.awayTeam)"
          >
            <!-- If both teams exist -->
            <q-card-section horizontal v-if="match.homeTeam && match.awayTeam" class="team-section">
              <q-img
                class="team-img"
                :src="getTeamImage(match.homeTeam, teamImages)"
                fit="contain"
              />
              <q-card-section class="flex flex-center">
                <div class="text-h6 text-center text-black">VS</div>
              </q-card-section>
              <q-img
                class="team-img"
                :src="getTeamImage(match.awayTeam, teamImages)"
                fit="contain"
              />
            </q-card-section>

            <!-- If it’s just an event -->
            <q-card-section horizontal v-else class="event-section">
              <q-img
                class="event-img"
                :src="getEventImage(match.matchName)"
                fit="contain"
              />
            </q-card-section>

            <q-separator />

            <q-card-section class="column items-center">
              <div class="text-h5 text-center text-black ellipsis" style="max-width: 100%;">
                {{ match.matchName }}
              </div>
              <div class="text-h6 text-center text-black">
                {{ match.date }}
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>
    </div>

    <!-- Share and ticket monitor -->
    <div class="q-pa-md q-gutter-sm row items-center" style="max-width: 500px">
      <q-btn
        v-if="getCookie('isAdministrator')"
        class="bg-white text-primary"
        icon="share"
        label="Übersicht teilen"
        @click="setTextShareForWhatsApp(txtMatchName)"
      />
      <q-btn
        v-if="txtHomeTeam === homeTeamFromTenant"
        class="bg-white text-primary"
        icon="notifications_active"
        label="Ticket-Monitor starten"
        :disable="!txtMatchId"
        @click="openTicketMonitor"
      />
    </div>

    <!-- List of participants and tickets -->
    <div class="q-pa-md bg-grey-10 text-white">

      <!-- Reservation area -->
      <div class="q-gutter-y-md column">
        <q-input dark outlined v-model="txtAnnotationsMatch" input-class="text-overline"
          type="textarea" :readonly="true">
        </q-input>
      </div>

      <!-- Participant area (Titel) -->
      <div class="q-pa-md">
        <q-toolbar class="bg-primary text-white">
          <q-toolbar-title class="text-overline">Anwesend ({{ presentParticipantObject.length }})</q-toolbar-title>
          <q-btn class="bg-white text-primary" icon="add" label="Neu" @click="addParticipant = true" />
        </q-toolbar>
      </div>

      <!-- List of participants -->
      <q-list dark bordered separator v-for="(el, i) in presentParticipantObject"
        :key="i"
        v-ripple>
        <q-item clickable v-ripple @click="onParticipantClick(el.presentParticipantParticipantId, el.presentParticipantParticipant, el.presentParticipantArrival, el.presentParticipantAnnotations, el.presentParticipantAction, el.presentParticipantReaction)">
          <q-item-section avatar>
            <q-avatar size="70px" color="deep-orange-14" text-color="white" v-if="el.presentParticipantParticipantAvatar === ''">
              {{ el.presentParticipantParticipant.substring(0, 1) }}
              <q-badge floating color="teal" v-if="isReservation(el.presentParticipantArrival, txtDoorOpeningTime)">reservieren</q-badge>
            </q-avatar>
            <q-avatar size="70px" v-if="el.presentParticipantParticipantAvatar !== ''">
              <img :src="getAvatar(el.presentParticipantParticipantAvatar, avatarImageList)">
              <q-badge floating color="teal" v-if="isReservation(el.presentParticipantArrival, txtDoorOpeningTime)">reservieren</q-badge>
            </q-avatar>
          </q-item-section>
          <q-item-section>
            <q-item-label overline>{{ el.presentParticipantParticipant }}</q-item-label>
            <q-item-label caption>{{ el.presentParticipantArrival }}</q-item-label>
            <q-item-label caption>{{ el.presentParticipantAnnotations }}</q-item-label>
            <q-item-label caption v-if="el.presentParticipantReaction !== ''">{{ el.presentParticipantReactionText }}</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>

      <!-- Ticket assignment area (Titel) -->
      <div class="q-pa-md" v-if="txtHomeTeam === homeTeamFromTenant">
        <q-toolbar class="bg-primary text-white">
            <q-toolbar-title class="text-overline">Karte weitergeben ({{ ticketGivenObject.length }}) oder bedarf ({{ ticketRequiredObject.length }})</q-toolbar-title>
            <q-btn class="bg-white text-primary" icon="credit_card" label="Zuweisung" @click="addTicketAssignment = true" v-if="getCookie('isAdministrator')" />
        </q-toolbar>
      </div>

      <!-- List of ticket assignments -->
      <q-list dark bordered separator v-for="(ticket, i) in ticketObject"
        :key="i"
        v-ripple>
          <q-item
            clickable
            v-ripple
            @click="onTicketAssignmentClick(
              ticket.ticketParticipantId,
              ticket.ticketParticipant,
              ticket.ticketArrival,
              ticket.ticketAnnotations,
              ticket.ticketAction,
              ticket.ticketReaction
            )"
          >
          <q-item-section>
            <q-item-label overline>
              {{
                ticket.ticketAction === 'brauche Karte'
                  ? '??? an ' + ticket.ticketParticipant
                  : ticket.ticketAction === 'meine Karte ist frei' && ticket.ticketReaction === ''
                    ? ticket.ticketParticipant + ' an ???'
                    : ticket.ticketAction === 'meine Karte ist frei'
                      ? ticket.ticketParticipant + ' an ' + ticket.ticketReaction
                      : ''
              }}
              </q-item-label>
              <q-item-label caption>{{ ticket.ticketAnnotations }}</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </div>

    <div class="q-pa-md q-gutter-sm">
      <!-- Share -->
      <q-dialog v-model="share" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Übersicht teilen</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <div class="q-pt-md">
              <q-input v-model="txtShare" filled type="textarea" rows="35" />
            </div>
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn flat label="Abbrechen" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <q-dialog v-model="ticketMonitorDialog" persistent>
        <q-card style="min-width: 350px; max-width: 500px; width: 100%">
          <q-card-section>
            <div class="text-h6">Ticket-Monitor starten</div>
            <div class="text-caption">{{ txtMatchName }}</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-input
              v-model="txtMonitorHomeTeam"
              class="q-pt-md"
              filled
              dense
              label="Heimteam"
            />
            <q-input
              v-model="txtMonitorAwayTeam"
              class="q-pt-md"
              filled
              dense
              label="Auswärtsteam"
            />
            <q-input
              v-model="txtMonitorRecipients"
              class="q-pt-md"
              filled
              dense
              label="E-Mail-Empfänger *"
              hint="Mehrere Adressen mit Semikolon trennen"
            />
            <q-select
              v-model="txtMonitorCategory"
              class="q-pt-md"
              filled
              dense
              label="Kategorie *"
              :options="ticketMonitorCategoryOptions"
            />
            <q-select
              v-model="txtMonitorDurationHours"
              class="q-pt-md"
              filled
              dense
              label="Dauer in Stunden *"
              :options="ticketMonitorDurationOptions"
              options-selected-class="text-deep-orange"
            />
            <div class="text-caption q-pt-md">Benachrichtigung: E-Mail</div>
          </q-card-section>

          <q-separator />

          <q-card-actions align="right">
            <q-btn flat label="Abbrechen" :disable="ticketMonitorLoading" v-close-popup />
            <q-btn
              color="primary"
              label="Monitor starten"
              :loading="ticketMonitorLoading"
              @click="createTicketMonitor"
            />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Start Dialogs participant -->
      <!-- Add participant -->
      <q-dialog v-model="addParticipant" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Teilnahme erfassen</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <div class="q-pt-md">
              <q-input filled dense v-model="txtParticipantNew" autofocus label="Name *" />
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtActionNew"
                :options="cbxActionOptionsHome"
                label="Aktion *"
                options-selected-class="text-deep-orange"
                v-if="txtHomeTeam === homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtActionNew"
                :options="cbxActionOptionsAway"
                label="Aktion *"
                options-selected-class="text-deep-orange"
                v-if="txtHomeTeam !== homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtArrivalNew"
                :options="cbxArrivalOptions"
                label="Ankunft"
                options-selected-class="text-deep-orange"
                v-if="txtActionNew === 'bin dabei'"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
             <q-input filled dense v-model="txtAnnotationsParticipantNew" type="textarea" label="Kommentar"/>
            </div>
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn flat label="Abbrechen" v-close-popup />
            <q-btn icon="save" label="Speichern" @click="addParticipantSave(txtParticipantNew, txtArrivalNew, txtAnnotationsParticipantNew, txtActionNew, txtMatchName, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" :disable="txtParticipantNew === '' || txtActionNew === ''" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Edit participant -->
      <q-dialog v-model="editParticipant" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Teilnahme ändern</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <div class="q-pt-md">
              <q-input filled dense v-model="txtParticipantParticipant" label="Name *" :readonly="false" v-if="txtParticipantReaction === ''" />
              <q-input filled dense v-model="txtParticipantParticipant" label="Name *" :readonly="true" v-if="txtParticipantReaction !== ''" />
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtParticipantAction"
                :options="cbxActionOptionsHome"
                label="Aktion *"
                :readonly="false"
                options-selected-class="text-deep-orange"
                v-if="txtParticipantReaction === '' &&  txtHomeTeam === homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtParticipantAction"
                :options="cbxActionOptionsAway"
                label="Aktion *"
                :readonly="false"
                options-selected-class="text-deep-orange"
                v-if="txtParticipantReaction === '' &&  txtHomeTeam !== homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtParticipantAction"
                :options="cbxActionOptionsHome"
                label="Aktion *"
                :readonly="true"
                options-selected-class="text-deep-orange"
                v-if="txtParticipantReaction !== '' &&  txtHomeTeam === homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtParticipantAction"
                :options="cbxActionOptionsAway"
                label="Aktion *"
                :readonly="true"
                options-selected-class="text-deep-orange"
                v-if="txtParticipantReaction !== '' &&  txtHomeTeam !== homeTeamFromTenant"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-select
                filled dense
                v-model="txtParticipantArrival"
                :options="cbxArrivalOptions"
                label="Ankunft"
                options-selected-class="text-deep-orange"
                v-if="txtParticipantAction === 'bin dabei'"
                >
              </q-select>
            </div>

            <div class="q-pt-md">
              <q-input class="text-italic" dense v-model="txtParticipantReaction" :readonly="true" v-if="txtParticipantReaction !== ''" />
            </div>
            <div class="q-pt-md">
              <q-input filled dense v-model="txtParticipantAnnotations" type="textarea" label="Kommentar"/>
            </div>
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn icon="delete" color="primary" @click="delParticipant = true" v-if=" getCookie('isAdministrator') && txtParticipantReaction === ''" />
            <q-btn flat label="Abbrechen" v-close-popup />
            <q-btn icon="save" label="Speichern" @click="editParticipantSave(txtParticipantId, txtParticipantParticipant, txtParticipantParticipantOld, txtParticipantArrival, txtParticipantAnnotations, txtParticipantAction, txtParticipantReaction, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" :disable="txtParticipantParticipant === '' || txtParticipantAction === ''" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Delete participant -->
      <q-dialog v-model="delParticipant" persistent>
        <q-card>
          <q-card-section class="row items-center">
            <q-avatar icon="delete" color="primary" text-color="white" />
            <span class="q-ml-sm">Datensatz löschen?</span>
          </q-card-section>

          <q-card-actions align="right">
            <q-btn flat label="Nein" color="primary" v-close-popup />
            <q-btn flat label="Ja" color="primary" @click="deleteParticipant(txtParticipantId, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>
      <!-- End Dialogs participant -->

      <!-- Start Dialogs ticket assignment-->
      <!-- Add ticket assignment -->
      <q-dialog v-model="addTicketAssignment" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Karte zuweisen</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-select v-model="txtTicketAssignmentGiven" :options="cbxTicketAssignmentGivenOptions" label="Karte von" />
            <q-select v-model="txtTicketAssignmentRequired" :options="cbxTicketAssignmentRequiredOptions" label="Karte an" />
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn flat label="Abbrechen" v-close-popup />
            <q-btn icon="save" label="Speichern" @click="addTicketAssignmentSave(txtTicketAssignmentGiven, txtTicketAssignmentRequired, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" :disable="txtTicketAssignmentGiven === '' || txtTicketAssignmentRequired === ''" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Edit ticket assignment -->
      <q-dialog v-model="editTicketAssignment" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Freigabe oder Bedarf ändern</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-input dense v-model="txtTicketParticipant" label="Name" />
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-select
              filled
              v-model="txtTicketAction"
              :options="cbxActionOptionsHome"
              label="Aktion"
              options-selected-class="text-deep-orange"
              v-if="txtHomeTeam === homeTeamFromTenant"
            >
            </q-select>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-select
              filled
              v-model="txtTicketAction"
              :options="cbxActionOptionsAway"
              label="Aktion"
              options-selected-class="text-deep-orange"
              v-if="txtHomeTeam !== homeTeamFromTenant"
            >
            </q-select>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <div class="q-pt-md">
              <q-input v-model="txtTicketAnnotations" filled type="textarea" label="Kommentar"/>
            </div>
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn icon="delete" color="primary" @click="delTicketAssignment = true" v-if="getCookie('isAdministrator')" />
            <q-btn flat label="Abbrechen" v-close-popup />
            <q-btn icon="save" label="Speichern" @click="editTicketAssignmentSave(txtTicketParticipantId, txtTicketParticipant, txtTicketParticipantOld, txtTicketArrival, txtTicketAnnotations, txtTicketAction, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" :disable="txtTicketParticipant === ''" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Edit ticket assigned -->
      <q-dialog v-model="editTicketAssigned" persistent>
        <q-card style="min-width: 350px">
          <q-card-section>
            <div class="text-h6">Kartenzuweisung</div>
          </q-card-section>

          <q-card-section class="q-pt-none">
            <q-input v-model="txtTicketAssignmentGiven" label="Karte von" :readonly="true"  />
            <q-input v-model="txtTicketAssignmentRequired" label="Karte an" :readonly="true" />
          </q-card-section>

          <q-separator />

          <q-card-actions class="text-primary" align="right">
            <q-btn icon="swipe_left" label="Aufheben" color="primary" @click="delTicketAssigned = true" v-if="getCookie('isAdministrator')" />
            <q-btn flat label="Abbrechen" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Delete ticket assignment -->
      <q-dialog v-model="delTicketAssignment" persistent>
        <q-card>
          <q-card-section class="row items-center">
            <q-avatar icon="delete" color="primary" text-color="white" />
            <span class="q-ml-sm">Datensatz löschen?</span>
          </q-card-section>

          <q-card-actions align="right">
            <q-btn flat label="Nein" color="primary" v-close-popup />
            <q-btn flat label="Ja" color="primary" @click="deleteTicketAssignment(txtTicketParticipantId, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>

      <!-- Delete ticket assigned -->
      <q-dialog v-model="delTicketAssigned" persistent>
        <q-card>
          <q-card-section class="row items-center">
            <q-avatar icon="swipe_left" color="primary" text-color="white" />
            <span class="q-ml-sm">Kartenzuweisung aufheben?</span>
          </q-card-section>

          <q-card-actions align="right">
            <q-btn flat label="Nein" color="primary" v-close-popup />
            <q-btn flat label="Ja" color="primary" @click="deleteTicketAssigned(txtTicketAssignedGiven, txtTicketAssignedRequired, txtMatchId, txtDoorOpeningTime, txtAnnotationsMatchOriginal)" v-close-popup />
          </q-card-actions>
        </q-card>
      </q-dialog>
      <!-- Start Dialogs ticket assignment-->
    </div>

    <q-img src="statics/images/AufGehtsSCF.png" class="header-image absolute-top" />
  </q-page>
</template>

<script>
import { useQuasar } from 'quasar'
import { getCookie, getAdminCode, getAvatar, getTeamImage, getEventImage, URLMatchManagementAPI } from 'src/boot/utils.js'
import { ref } from 'vue'
import { v4 as uuidv4 } from 'uuid'

const _constMatchId = ref('')
const _constHomeTeam = ref('')
const _constAwayTeam = ref('')
const _constMatchName = ref('')
const _constDoorOpeningTime = ref('')
const _constAnnotationsMatchOriginal = ref('')
const _constAnnotationsMatch = ref('')
const _constArrivalElements = []

const _constParticipantId = ref('')
const _constParticipantParticipant = ref('')
const _constParticipantParticipantOld = ref('')
const _constParticipantArrival = ref('')
const _constParticipantAnnotations = ref('')
const _constParticipantAction = ref('')
const _constParticipantReaction = ref('')

const _constTicketParticipantRow = ref(0)
const _constTicketParticipantId = ref('')
const _constTicketParticipant = ref('')
const _constTicketParticipantOld = ref('')
const _constTicketArrival = ref('')
const _constTicketAnnotations = ref('')
const _constTicketAction = ref('')

const _constTicketAssignmentGivenElements = []
const _constTicketAssignmentRequiredElements = []
const _constTicketAssignmentGiven = ref('')
const _constTicketAssignmentRequired = ref('')

const _constParticipantList = ref('')
const _constParticipantListFormattedForWhatsApp = ref('')
const _constTicketList = ref('')
const _constShare = ref('')

const _constAdminCode = ref('')
const _constHomeTeamFromTenant = ref('')
const _constStandardTextFromTenant = ref('')

let _TenantId
let _Season
let _URLTenant
let _URLMatch
let _URLParticipant
let _URLMember
let _URLTeam
let _URLAvatar
let _URLTicketMonitor

export default {
  name: 'ListParticipant',

  setup () {
    const $q = useQuasar()

    return {
      varAdminCode: ref(_constAdminCode),

      txtMatchId: ref(_constMatchId),
      txtHomeTeam: ref(_constHomeTeam),
      txtAwayTeam: ref(_constAwayTeam),
      txtMatchName: ref(_constMatchName),
      txtDoorOpeningTime: ref(_constDoorOpeningTime),
      txtAnnotationsMatchOriginal: ref(_constAnnotationsMatchOriginal),
      txtAnnotationsMatch: ref(_constAnnotationsMatch),
      cbxArrivalOptions: ref(_constArrivalElements),

      homeTeamFromTenant: ref(_constHomeTeamFromTenant),

      onParticipantCreated () {
        $q.notify({
          type: 'positive',
          message: 'Teilnahme wurde erfolgreich erfasst!'
        })
      },

      onParticipantUpdated () {
        $q.notify({
          type: 'positive',
          message: 'Teilnahme wurde erfolgreich aktualisiert!'
        })
      },

      onParticipantDeleted () {
        $q.notify({
          message: 'Teilnahme wurde erfolgreich gelöscht!',
          color: 'orange'
        })
      },

      onTicketMonitorCreated () {
        $q.notify({
          type: 'positive',
          message: 'Ticket-Monitor wurde erfolgreich gestartet!'
        })
      },

      onTicketMonitorFailed (message) {
        $q.notify({
          type: 'negative',
          message
        })
      },

      onAssignmentCreated () {
        $q.notify({
          type: 'positive',
          message: 'Zuweisung wurde erfolgreich erfasst!'
        })
      },

      OnTicketAssignedDeleted () {
        $q.notify({
          message: 'Zuweisung wurde erfolgreich aufgehoben!',
          color: 'orange'
        })
      },

      onTicketAssigmentUpdated () {
        $q.notify({
          type: 'positive',
          message: 'Freigabe/Bedarf wurde erfolgreich aktualisert!'
        })
      },

      onTicketAssigmentDeleted () {
        $q.notify({
          message: 'Fregabe/Bedarf wurde erfolgreich gelöscht!',
          color: 'orange'
        })
      },

      onParticipantAlreadyExists () {
        $q.notify({
          type: 'negative',
          message: 'Diese Teilnahme besteht bereits!'
        })
      },

      addParticipant: ref(false),
      editParticipant: ref(false),
      delParticipant: ref(false),
      share: ref(false),
      ticketMonitorDialog: ref(false),
      ticketMonitorLoading: ref(false),
      txtMonitorHomeTeam: ref(''),
      txtMonitorAwayTeam: ref(''),
      txtMonitorRecipients: ref(''),
      txtMonitorCategory: ref(''),
      txtMonitorDurationHours: ref(null),
      ticketMonitorDurationOptions: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
      ticketMonitorCategoryOptions: [
        'Kat. 1',
        'Kat. 2',
        'Kat. 3',
        'Kat. 4',
        'Kat. 5',
        'Kat. 6',
        'Kat. 7',
        'Stehplatz Nordtribüne',
        'Stehplatz Südtribüne',
        'Kat. 1 Sichteinschränkung',
        'Kat. 2 Sichteinschränkung',
        'Kat. 3 Sichteinschränkung',
        'Kat. 4 Sichteinschränkung',
        'Kat. 5 Sichteinschränkung',
        'Kat. 6 Sichteinschränkung'
      ],

      addTicketAssignment: ref(false),
      editTicketAssignment: ref(false),
      editTicketAssigned: ref(false),
      delTicketAssignment: ref(false),
      delTicketAssigned: ref(false),

      txtParticipantId: ref(_constParticipantId),
      txtParticipantParticipant: ref(_constParticipantParticipant),
      txtParticipantParticipantOld: ref(_constParticipantParticipantOld),
      txtParticipantArrival: ref(_constParticipantArrival),
      txtParticipantAnnotations: ref(_constParticipantAnnotations),
      txtParticipantAction: ref(_constParticipantAction),
      txtParticipantReaction: ref(_constParticipantReaction),

      cbxActionOptionsHome: ['bin dabei', 'brauche Karte', 'meine Karte ist frei'],
      cbxActionOptionsAway: ['bin dabei'],

      intTicketParticipantRow: ref(_constTicketParticipantRow),
      txtTicketParticipantId: ref(_constTicketParticipantId),
      txtTicketParticipant: ref(_constTicketParticipant),
      txtTicketParticipantOld: ref(_constTicketParticipantOld),
      txtTicketArrival: ref(_constTicketArrival),
      txtTicketAnnotations: ref(_constTicketAnnotations),
      txtTicketAction: ref(_constTicketAction),

      txtParticipantNew: ref(''),
      txtArrivalNew: ref(''),
      txtAnnotationsParticipantNew: ref(''),
      txtActionNew: ref('bin dabei'),

      cbxTicketAssignmentGivenOptions: ref(_constTicketAssignmentGivenElements),
      cbxTicketAssignmentRequiredOptions: ref(_constTicketAssignmentRequiredElements),
      txtTicketAssignmentGiven: ref(_constTicketAssignmentGiven),
      txtTicketAssignedGiven: ref(_constTicketAssignmentGiven),
      txtTicketAssignmentRequired: ref(_constTicketAssignmentRequired),
      txtTicketAssignedRequired: ref(_constTicketAssignmentRequired),

      txtShare: ref(_constShare)
    }
  },

  data () {
    return {

      bodyText: 'Um diese Applikation für deinen Fanclub freizuschalten, benötigen wir einige Eckdaten. Bitte sende eine E-Mail an aufgehtsscf@gmail.com mit einer Kontakt-E-Mail-Adresse und dem Namen deiner Fan-Community. Du erhältst schnellstmöglich von uns einen kostenlosen Aktivierungscode.',

      getCookie,
      getAdminCode,
      getAvatar,
      getTeamImage,
      getEventImage,
      URLMatchManagementAPI,
      teamImages: [],
      avatarImageList: [],

      activeMatchObject: [
        {
          matchId: '',
          homeTeam: '',
          awayTeam: '',
          matchName: '',
          doorOpeningtime: '',
          annotations: '',
          date: ''
        }
      ],
      currentIndex: 0,
      offsetX: 0,
      transition: '',
      swipeThreshold: 120,

      participantObject: [
        {
          participantId: '',
          timestamp: '',
          matchId: '',
          participant: '',
          participantAvatar: '',
          participantAvatarIsCustomized: '',
          participantImageURL: '',
          arrival: '',
          annotations: '',
          action: '',
          reaction: ''
        }
      ],
      reservation: '',

      presentParticipantObject: [
        {
          presentParticipantParticipantId: '',
          presentParticipantMatchName: '',
          presentParticipantParticipant: '',
          presentParticipantParticipantAvatar: '',
          presentParticipantParticipantAvatarIsCustomized: '',
          presentParticipantParticipantImageURL: '',
          presentParticipantArrival: '',
          presentParticipantAnnotations: '',
          presentParticipantAction: '',
          presentParticipantReaction: '',
          presentParticipantReactionText: ''
        }
      ],

      ticketObject: [
        {
          ticketParticipantId: '',
          ticketParticipant: '',
          ticketArrival: '',
          ticketAnnotations: '',
          ticketAction: '',
          ticketReaction: ''
        }
      ],

      ticketGivenObject: [
        {
          ticketGivenParticipantId: '',
          ticketGivenParticipant: ''
        }
      ],

      ticketRequiredObject: [
        {
          ticketRequiredParticipantId: '',
          ticketRequiredParticipant: ''
        }
      ],

      ticketAssignedObject: [
        {
          ticketAssignedParticipantId: '',
          ticketAssignedParticipant: ''
        }
      ],

      memberObject: [
        {
          member: '',
          avatar: '',
          customized: '',
          ImageURL: ''
        }
      ]
    }
  },

  computed: {
    cardTransform () {
      return `translateX(${this.offsetX}px) rotate(${this.offsetX / 20}deg)`
    }
  },

  mounted () {
    this.setVariables().then(() => {
      this.getTenantId().then(() => {
        this.getTableTeam().then(() => {
          this.getTableAvatar().then(() => {
            this.getTableMember().then(() => {
              this.getTableActiveMatch()
            })
          })
        })
      })
    })
  },

  methods: {
    openTicketMonitor () {
      this.txtMonitorHomeTeam = _constHomeTeam.value
      this.txtMonitorAwayTeam = _constAwayTeam.value
      this.txtMonitorRecipients = ''
      this.txtMonitorCategory = ''
      this.txtMonitorDurationHours = null
      this.ticketMonitorDialog = true
    },

    async createTicketMonitor () {
      const recipients = this.txtMonitorRecipients
        .split(';')
        .map(recipient => recipient.trim())
        .filter(Boolean)
      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      const durationHours = Number(this.txtMonitorDurationHours)

      if (recipients.length === 0 || recipients.some(recipient => !emailPattern.test(recipient))) {
        this.onTicketMonitorFailed('Bitte gib mindestens eine gültige E-Mail-Adresse ein.')
        return
      }
      if (recipients.join(';').length > 400) {
        this.onTicketMonitorFailed('Die E-Mail-Empfänger dürfen zusammen höchstens 400 Zeichen lang sein.')
        return
      }
      if (!this.txtMonitorCategory.trim()) {
        this.onTicketMonitorFailed('Bitte gib eine Kategorie ein.')
        return
      }
      if (!Number.isInteger(durationHours) || durationHours < 1 || durationHours > 10) {
        this.onTicketMonitorFailed('Bitte wähle eine Laufzeit zwischen 1 und 10 Stunden.')
        return
      }

      this.ticketMonitorLoading = true
      try {
        const response = await this.$axios.post(`${_URLTicketMonitor}/${_TenantId}`, {
          homeTeam: this.txtMonitorHomeTeam.trim(),
          awayTeam: this.txtMonitorAwayTeam.trim(),
          notificationType: 'Email',
          notificationTo: recipients,
          category: this.txtMonitorCategory.trim(),
          durationHours
        })

        if (response.status !== 201) {
          this.onTicketMonitorFailed(`Unerwarteter Status beim Erstellen des Ticket-Monitors: ${response.status}`)
          return
        }

        this.ticketMonitorDialog = false
        this.onTicketMonitorCreated()
      } catch (error) {
        const responseData = error.response && error.response.data
        const message = typeof responseData === 'string'
          ? responseData
          : (responseData && (responseData.message || responseData.title)) || error.message
        this.onTicketMonitorFailed(message || 'Ticket-Monitor konnte nicht erstellt werden.')
      } finally {
        this.ticketMonitorLoading = false
      }
    },

    getCardStyle (i) {
      const depth = i - this.currentIndex

      if (i < this.currentIndex) {
        // previous card → peek + subtle tilt when swiping right
        const peekX = this.offsetX > 0 ? this.offsetX / 3 : 0
        const tilt = this.offsetX > 0 ? Math.min(this.offsetX / 30, 5) : 0 // max 5deg
        return {
          transform: `scale(${1 - Math.abs(depth) * 0.05}) translateY(${Math.abs(depth) * 10}px) translateX(${peekX}px) rotate(${tilt}deg)`,
          zIndex: 100 - Math.abs(depth),
          opacity: this.offsetX > 0 ? 0.9 : 1
        }
      }

      if (i === this.currentIndex) {
        // top card → draggable with tilt
        return {
          transform: `translateX(${this.offsetX}px) rotate(${this.offsetX / 20}deg)`,
          transition: this.transition,
          zIndex: 100
        }
      }

      // next cards → stacked below
      return {
        transform: `scale(${1 - depth * 0.05}) translateY(${depth * 10}px)`,
        zIndex: 100 - depth
      }
    },

    onPan (evt) {
      if (evt.isFirst) {
        this.transition = ''
      }

      if (evt.isFinal) {
        const threshold = 120 // px
        if (Math.abs(this.offsetX) > threshold) {
          this.transition = 'transform 0.3s ease-out'

          if (this.offsetX < 0 && this.currentIndex < this.activeMatchObject.length - 1) {
            // swipe left → next card
            this.offsetX = -window.innerWidth
            setTimeout(() => this.showNext(), 300)
          } else if (this.offsetX > 0 && this.currentIndex > 0) {
            // swipe right → previous card
            this.offsetX = window.innerWidth
            setTimeout(() => this.showPrev(), 300)
          } else {
            // no card in that direction → snap back
            this.offsetX = 0
          }
        } else {
          // not far enough → snap back
          this.transition = 'transform 0.2s ease-out'
          this.offsetX = 0
        }
      } else {
        // dragging
        this.offsetX = evt.offset.x
      }
    },

    showNext () {
      this.currentIndex++
      this.resetCardPosition()
      this.selectMatch(this.currentIndex)
    },

    showPrev () {
      this.currentIndex--
      this.resetCardPosition()
      this.selectMatch(this.currentIndex)
    },

    resetCardPosition () {
      this.transition = ''
      this.offsetX = 0
    },

    selectMatch (index) {
      const m = this.activeMatchObject[index]
      if (!m) return
      this.onMatchClick(
        m.matchId,
        m.homeTeam,
        m.awayTeam,
        m.matchName,
        m.doorOpeningtime,
        m.annotations,
        m.date,
        index
      )
    },

    getColorClass (homeTeam, awayTeam) {
      if (awayTeam === _constHomeTeamFromTenant.value) {
        return 'bg-awaygame'
      } else if (homeTeam === '' && awayTeam === '') {
        return 'bg-event'
      }
      return '' // Default styling Heimspiele
    },

    setVariables () {
      _constAdminCode.value = getAdminCode(getCookie('applicationCode'))
      _URLTenant = URLMatchManagementAPI + '/Tenant'
      _URLMatch = URLMatchManagementAPI + '/Match'
      _URLParticipant = URLMatchManagementAPI + '/Participant'
      _URLMember = URLMatchManagementAPI + '/Member'
      _URLTeam = URLMatchManagementAPI + '/Team'
      _URLAvatar = URLMatchManagementAPI + '/Avatar'
      _URLTicketMonitor = URLMatchManagementAPI + '/TicketMonitor'

      this.activeMatchObject = []
      this.teamImages = []
      this.avatarImageList = []
      this.participantObject = []
      this.presentParticipantObject = []
      this.ticketObject = []
      this.ticketGivenObject = []
      this.ticketRequiredObject = []
      this.ticketAssignedObject = []

      return Promise.resolve()
    },

    isReservation (_participantArrival, _matchTime) {
      if (_participantArrival !== '') {
        if (parseInt(_participantArrival.substring(0, 2)) === parseInt(_matchTime.substring(0, 2)) &&
        _participantArrival.substring(3, 5) === _matchTime.substring(3, 5)) { return true } else { return false }
      }
      return false
    },

    getTableTeam () {
      return new Promise((resolve, reject) => {
        this.teamImages = []

        this.$axios.get(`${_URLTeam}/${_TenantId}`)
          .then((res) => {
            if (res.status === 200) {
              for (let index = 0; index < res.data.length; index++) {
                const teamName = res.data[index].name.trim()
                const imageURL = res.data[index].imageURL || ''
                this.teamImages.push({
                  label: teamName,
                  value: teamName,
                  image: imageURL ? URLMatchManagementAPI + imageURL : URLMatchManagementAPI + '/images/teams/QuestionMark.svg'
                })
              }
              this.teamImages.sort((a, b) => a.label.localeCompare(b.label))
              resolve()
            } else {
              console.log('Unexpected status code:', res.status)
              reject(new Error('Unexpected status code'))
            }
          })
          .catch((err) => {
            console.log(err)
            reject(err)
          })
      })
    },

    getTableAvatar () {
      return new Promise((resolve, reject) => {
        this.avatarImageList = []

        this.$axios.get(`${_URLAvatar}/${_TenantId}`)
          .then((res) => {
            if (res.status === 200) {
              for (let index = 0; index < res.data.length; index++) {
                const avatarName = res.data[index].name.trim()
                const imageURL = res.data[index].imageURL || ''
                this.avatarImageList.push({
                  label: avatarName,
                  value: avatarName,
                  avatar: imageURL ? URLMatchManagementAPI + imageURL : ''
                })
              }
              this.avatarImageList.sort((a, b) => a.label.localeCompare(b.label))
              resolve()
            } else {
              console.log('Unexpected status code:', res.status)
              reject(new Error('Unexpected status code'))
            }
          })
          .catch((err) => {
            console.log(err)
            reject(err)
          })
      })
    },

    getTenantId () {
      return new Promise((resolve, reject) => {
        this.$axios.get(`${_URLTenant}/code/${_constAdminCode.value}`)
          .then((res) => {
            if (res.status === 200) {
              _TenantId = res.data.id
              _Season = res.data.season
              _constHomeTeamFromTenant.value = res.data.homeTeam
              _constStandardTextFromTenant.value = res.data.standardText
              resolve()
            } else {
              console.log('Unexpected status code:', res.status)
              reject(new Error('Unexpected status code'))
            }
          })
          .catch((err) => {
            console.log(err)
            reject(err)
          })
      })
    },

    getTableMember () {
      return new Promise((resolve, reject) => {
        this.memberObject = []

        this.$axios.get(`${_URLMember}/${_TenantId}`)
          .then((res) => {
            if (res.status === 200) {
              for (let index = 0; index < res.data.length; index++) {
                const _imageURL = res.data[index].ImageURL || res.data[index].imageURL || res.data[index].imageUrl || res.data[index].ImageUrl || ''
                this.setMemberObject(res.data[index].name.trim(), res.data[index].avatar.trim(), res.data[index].isCustomized, _imageURL)
              }
              resolve()
            } else {
              console.log('Unexpected status code:', res.status)
              reject(new Error('Unexpected status code'))
            }
          })
          .catch((err) => {
            console.log(err)
            reject(err)
          })
      })
    },

    setMemberObject (_member, _avatar, _customized, _imageURL) {
      this.memberObject.push({ member: _member, avatar: _avatar, customized: _customized, ImageURL: _imageURL })
    },

    getTableActiveMatch () {
      this.activeMatchObject = []
      this.participantObject = []
      this.presentParticipantObject = []
      this.ticketObject = []
      this.ticketGivenObject = []
      this.ticketRequiredObject = []
      this.ticketAssignedObject = []

      this.$axios.get(`${_URLMatch}/${_TenantId}/${_Season}/active/true`)
        .then((res) => {
          for (let index = 0; index < res.data.length; index++) {
            this.setActiveMatchObject(res.data[index].id, res.data[index].homeTeam, res.data[index].awayTeam, res.data[index].name.trim(), res.data[index].doorOpeningTime, res.data[index].annotations.trim(), res.data[index].date)
          }

          if (res.data.length > 0) {
            this.onMatchClick(this.activeMatchObject[0].matchId, this.activeMatchObject[0].homeTeam, this.activeMatchObject[0].awayTeam, this.activeMatchObject[0].matchName, this.activeMatchObject[0].doorOpeningtime, this.activeMatchObject[0].annotations, this.activeMatchObject[0].date, 0)
          }
        })
        .catch((err) => console.log(err))
    },

    setActiveMatchObject (_matchId, _homeTeam, _awayTeam, _matchName, _doorOpeningTime, _annotations, _date) {
      this.activeMatchObject.push({ matchId: _matchId, homeTeam: _homeTeam, awayTeam: _awayTeam, matchName: _matchName, doorOpeningtime: _doorOpeningTime, annotations: _annotations, date: _date })

      // Sort array of objects
      this.activeMatchObject.sort((a, b) => {
        // Convert date strings to ISO format for accurate comparison
        const dateA = a.date.slice(6, 10) + '-' + a.date.slice(3, 5) + '-' + a.date.slice(0, 2) + 'T' + a.date.slice(13)
        const dateB = b.date.slice(6, 10) + '-' + b.date.slice(3, 5) + '-' + b.date.slice(0, 2) + 'T' + b.date.slice(13)

        return new Date(dateA) - new Date(dateB)
      })
    },

    onMatchClick (_matchId, _homeTeam, _awayTeam, _matchName, _doorOpeningTime, _annotationsMatch, _date, _index = null) {
      _constMatchId.value = _matchId
      _constHomeTeam.value = _homeTeam
      _constAwayTeam.value = _awayTeam
      _constMatchName.value = _matchName.trim() + ' ' + _date
      _constDoorOpeningTime.value = _doorOpeningTime

      const isEvent = _homeTeam === '' && _awayTeam === ''

      this.loadReloadData(_matchId, _doorOpeningTime, _annotationsMatch, isEvent)

      // keep track of the current index
      if (_index !== null) {
        this.currentIndex = _index
      } else {
      // fallback: find the index by matchId
        this.currentIndex = this.activeMatchObject.findIndex(m => m.matchId === _matchId)
      }
    },

    loadReloadData (_matchId, _doorOpeningTime, _annotationsMatch, isEvent = false) {
      this.setArrivalElements(_doorOpeningTime, isEvent)
      this.getTableParticipant(_matchId, _doorOpeningTime, _annotationsMatch)
    },

    setTextShare (_matchName) {
      _constShare.value = _matchName + '\n\nAnwesend (' + this.presentParticipantObject.length + '):\n' + _constParticipantList.value
      if (_constHomeTeam.value === _constHomeTeamFromTenant.value) {
        _constShare.value += '\nKarte weitergeben (' + this.ticketGivenObject.length + ') oder bedarf (' + this.ticketRequiredObject.length + '):\n' + _constTicketList.value
      }
      _constShare.value += '\n' + _constAnnotationsMatch.value
      this.share = true
    },

    setTextShareForWhatsApp (_matchName) {
      _constShare.value = '*' + _matchName + '*\n\n*Anwesend (' + this.presentParticipantObject.length + '):*\n\n' + _constParticipantListFormattedForWhatsApp.value
      if (_constHomeTeam.value === _constHomeTeamFromTenant.value) {
        _constShare.value += '\n*Karte weitergeben (' + this.ticketGivenObject.length + ') oder bedarf (' + this.ticketRequiredObject.length + '):*\n\n' + _constTicketList.value
      }
      _constShare.value += '\n' + _constAnnotationsMatch.value
      this.share = true
    },

    onParticipantClick (_participantId, _participant, _arrival, _annotations, _action, _reaction) {
      _constParticipantId.value = _participantId
      _constParticipantParticipant.value = _participant
      _constParticipantParticipantOld.value = _participant
      _constParticipantArrival.value = _arrival
      _constParticipantAnnotations.value = _annotations
      _constParticipantAction.value = _action
      if (_reaction !== '') {
        _constParticipantReaction.value = _reaction
      } else {
        _constParticipantReaction.value = ''
      }

      this.editParticipant = true
    },

    addParticipantSave (_participant, _arrival, _annotations, _action, _matchName, _matchId, _time, _annotationsMatch) {
      if (_action !== 'bin dabei') _arrival = ''

      const _participants = this.participantObject.map(el => el.participant)
      const _participantExists = _participants.includes(_participant)

      if (_participantExists) {
        this.onParticipantAlreadyExists()
      } else {
        const _constNewGuid = uuidv4()
        const _constCreationTime = new Date()

        const newParticipant = {
          id: _constNewGuid,
          creationTime: _constCreationTime,
          lastModificationTime: null,
          tenantId: _TenantId,
          name: _participant.trim(),
          arrival: _arrival,
          annotations: _annotations.trim(),
          action: _action,
          reaction: '',
          matchId: _matchId
        }

        this.$axios.post(`${_URLParticipant}/${_TenantId}`, newParticipant)
          .then((res) => {
            if (res.status === 201) {
              this.onParticipantCreated()
              this.loadReloadData(_matchId, _time, _annotationsMatch)
            } else {
              console.log('Unexpected status code:', res.status)
            }
          })
          .catch((err) => console.log(err))
      }
    },

    editParticipantSave (_participantId, _participant, _participantOld, _arrival, _annotations, _action, _reaction, _matchId, _time, _annotationsMatch) {
      if (_action !== 'bin dabei') _arrival = ''

      const _participants = this.participantObject.map(el => el.participant)
      const _participantExists = _participants.includes(_participant) && _participant !== _participantOld

      if (_participantExists) {
        this.onParticipantAlreadyExists()
      } else {
        const updParticipant = {
          id: _participantId,
          creationTime: null,
          lastModificationTime: null,
          tenantId: _TenantId,
          name: _participant.trim(),
          arrival: _arrival,
          annotations: _annotations.trim(),
          action: _action,
          reaction: _reaction,
          matchId: _matchId
        }
        this.$axios.put(`${_URLParticipant}/${_TenantId}/${_participantId}`, updParticipant)
          .then((res) => {
            if (res.status === 200) {
              this.onParticipantUpdated()
              this.loadReloadData(_matchId, _time, _annotationsMatch)
            } else {
              console.log('Unexpected status code:', res.status)
            }
          })
          .catch((err) => console.log(err))
      }
    },

    deleteParticipant (_participantId, _matchId, _time, _annotationsMatch) {
      this.$axios.delete(`${_URLParticipant}/${_TenantId}/participant/${_participantId}`)
        .then((res) => {
          if (res.status === 200) {
            this.onParticipantDeleted()
            this.loadReloadData(_matchId, _time, _annotationsMatch)
            this.editParticipant = false
          } else {
            console.log('Unexpected status code:', res.status)
          }
        })
        .catch((err) => console.log(err))
    },

    onTicketAssignmentClick (_ticketParticipantId, _participant, _arrival, _annotations, _action, _reaction) {
      _constTicketParticipantId.value = _ticketParticipantId
      _constTicketParticipant.value = _participant
      _constTicketParticipantOld.value = _participant
      _constTicketArrival.value = _arrival
      _constTicketAnnotations.value = _annotations
      _constTicketAction.value = _action

      if (_reaction !== '') {
        _constTicketAssignmentGiven.value = _participant
        _constTicketAssignmentRequired.value = _reaction
        this.editTicketAssignment = false
        this.editTicketAssigned = true
      } else {
        _constTicketAssignmentRequired.value = ''
        _constTicketAssignmentGiven.value = ''
        this.editTicketAssignment = true
        this.editTicketAssigned = false
      }
    },

    addTicketAssignmentSave (_ticketAssignmentGiven, _ticketAssignmentRequired, _matchId, _doorOpeningTime, _annotationsMatch) {
      const _ticketGivenParticipantId = this.ticketGivenObject.find(el => el.ticketGivenParticipant === _ticketAssignmentGiven)?.ticketGivenParticipantId
      if (typeof _ticketGivenParticipantId !== 'undefined') {
        this.$axios.put(`${_URLParticipant}/${_TenantId}/${_ticketGivenParticipantId}/given?reaction=${_ticketAssignmentRequired}`)
          .then((res) => {
            if (res.status === 200) {
              const _ticketRequiredParticipantId = this.ticketRequiredObject.find(el => el.ticketRequiredParticipant === _ticketAssignmentRequired)?.ticketRequiredParticipantId
              if (typeof _ticketRequiredParticipantId !== 'undefined') {
                this.$axios.put(`${_URLParticipant}/${_TenantId}/${_ticketRequiredParticipantId}/required?reaction=${_ticketAssignmentGiven}`)
                  .then((res2) => {
                    if (res2.status === 200) {
                      this.onAssignmentCreated()
                      this.loadReloadData(_matchId, _doorOpeningTime, _annotationsMatch)
                    }
                  })
                  .catch((err2) => console.log(err2))
              }
            }
          })
          .catch((err) => console.log(err))
      }
    },

    deleteTicketAssigned (_ticketAssignedGiven, _ticketAssignedRequired, _matchId, _doorOpeningTime, _annotationsMatch) {
      const _ticketAssignedGivenParticipantId = this.ticketAssignedObject.find(el => el.ticketAssignedParticipant === _ticketAssignedGiven)?.ticketAssignedParticipantId
      if (typeof _ticketAssignedGivenParticipantId !== 'undefined') {
        this.$axios.put(`${_URLParticipant}/${_TenantId}/${_ticketAssignedGivenParticipantId}/given?reaction=null`)
          .then((res) => {
            if (res.status === 200) {
              const _ticketAssignedRequiredParticipantId = this.ticketAssignedObject.find(el => el.ticketAssignedParticipant === _ticketAssignedRequired)?.ticketAssignedParticipantId
              if (typeof _ticketAssignedRequiredParticipantId !== 'undefined') {
                this.$axios.put(`${_URLParticipant}/${_TenantId}/${_ticketAssignedRequiredParticipantId}/required?reaction=null`)
                  .then((res2) => {
                    if (res2.status === 200) {
                      this.editTicketAssigned = false
                      this.OnTicketAssignedDeleted()
                      this.loadReloadData(_matchId, _doorOpeningTime, _annotationsMatch)
                    }
                  })
                  .catch((err2) => console.log(err2))
              }
            }
          })
          .catch((err) => console.log(err))
      }
    },

    editTicketAssignmentSave (_ticketParticipantId, _participant, _participantOld, _arrival, _annotations, _action, _matchId, _time, _annotationsMatch) {
      if (_action !== 'bin dabei') _arrival = ''

      const _participants = this.ticketObject.map(el => el.ticketParticipant)
      const _participantExists = _participants.includes(_participant) && _participant !== _participantOld
      if (_participantExists) {
        this.onParticipantAlreadyExists()
      } else {
        const updParticipant = {
          id: _ticketParticipantId,
          creationTime: null,
          lastModificationTime: null,
          tenantId: _TenantId,
          name: _participant,
          arrival: _arrival,
          annotations: _annotations,
          action: _action,
          reaction: '',
          matchId: _matchId
        }
        this.$axios.put(`${_URLParticipant}/${_TenantId}/${_ticketParticipantId}`, updParticipant)
          .then((res) => {
            if (res.status === 200) {
              this.onTicketAssigmentUpdated()
              this.loadReloadData(_matchId, _time, _annotationsMatch)
              this.editTicketAssignment = false
            } else {
              console.log('Unexpected status code:', res.status)
            }
          })
          .catch((err) => console.log(err))
      }
    },

    deleteTicketAssignment (_ticketParticipantId, _matchId, _time, _annotationsMatch) {
      this.$axios.delete(`${_URLParticipant}/${_TenantId}/participant/${_ticketParticipantId}`)
        .then((res) => {
          if (res.status === 200) {
            this.onTicketAssigmentDeleted()
            this.loadReloadData(_matchId, _time, _annotationsMatch)
            this.editTicketAssignment = false
          } else {
            console.log('Unexpected status code:', res.status)
          }
        })
        .catch((err) => console.log(err))
    },

    getTableParticipant (_matchId, _doorOpeningTime, _annotationsMatch) {
      this.participantObject = []
      this.presentParticipantObject = []
      this.ticketObject = []
      this.ticketGivenObject = []
      this.ticketRequiredObject = []
      this.ticketAssignedObject = []

      this.reservation = ''
      _constParticipantList.value = ''
      _constParticipantListFormattedForWhatsApp.value = ''
      _constAnnotationsMatch.value = ''
      _constTicketList.value = ''

      this.$axios.get(`${_URLParticipant}/${_TenantId}/${_matchId}`)
        .then((res) => {
          for (let index = 0; index < res.data.length; index++) {
            const _memberEntry = this.memberObject.find(el => el.member === res.data[index].name.trim())
            let _participantAvatar = _memberEntry?.avatar
            if (typeof _participantAvatar === 'undefined') _participantAvatar = ''
            let _participantAvatarIsCustomized = _memberEntry?.customized
            if (typeof _participantAvatarIsCustomized === 'undefined') _participantAvatarIsCustomized = false
            let _participantImageURL = _memberEntry?.ImageURL
            if (typeof _participantImageURL === 'undefined') _participantImageURL = ''

            this.setParticipantObject(res.data[index].id, res.data[index].creationTime, res.data[index].matchId, res.data[index].name.trim(), _participantAvatar, _participantAvatarIsCustomized, _participantImageURL, res.data[index].arrival, res.data[index].annotations.trim(), res.data[index].action, res.data[index].reaction)
          }

          this.fillObjects(_matchId, _doorOpeningTime, _annotationsMatch)
        })
        .catch((err) => console.log(err))
    },

    setParticipantObject (_participantId, _timestamp, _matchId, _participant, _participantAvatar, _participantAvatarIsCustomized, _participantImageURL, _arrival, _annotations, _action, _reaction) {
      this.participantObject.push({ participantId: _participantId, timestamp: _timestamp, matchId: _matchId, participant: _participant, participantAvatar: _participantAvatar, participantAvatarIsCustomized: _participantAvatarIsCustomized, participantImageURL: _participantImageURL, arrival: _arrival, annotations: _annotations, action: _action, reaction: _reaction })

      // Sort array of objects
      this.participantObject.sort((a, b) => {
        // Normalize empty arrival values to '24:00'
        const arrivalA = a.arrival === '' ? '24:00' : a.arrival
        const arrivalB = b.arrival === '' ? '24:00' : b.arrival

        // Parse arrival times into comparable numbers (hours and minutes)
        const timeA = arrivalA.split(':').map(Number)
        const timeB = arrivalB.split(':').map(Number)

        // Compare hours first, then minutes
        return timeA[0] - timeB[0] || timeA[1] - timeB[1]
      })
    },

    fillObjects (_matchId, _doorOpeningTime, _annotationsMatch) {
      const matchName = this.activeMatchObject.find(el => el.matchId === _matchId)?.matchName
      this.participantObject.forEach(el => {
        if (el.action === 'bin dabei') this.setPresentParticipantObject(el.participantId, matchName, el.participant, el.participantAvatar, el.participantAvatarIsCustomized, el.participantImageURL, el.arrival, el.annotations, el.action, el.reaction)

        if (el.action === 'meine Karte ist frei' || (el.action === 'brauche Karte' && el.reaction === '')) this.setTicketObject(el.participantId, el.participant, el.arrival, el.annotations, el.action, el.reaction)

        if (el.action === 'meine Karte ist frei' && el.reaction === '') this.setTicketGivenObject(el.participantId, el.participant)

        if (el.action === 'brauche Karte' && el.reaction === '') this.setTicketRequiredObject(el.participantId, el.participant)

        if (el.reaction !== '') this.setTicketAssignedObject(el.participantId, el.participant)
      })

      this.presentParticipantObject.forEach(el => {
        _constParticipantList.value += el.presentParticipantParticipant.trim()
        if (el.presentParticipantArrival !== '') _constParticipantListFormattedForWhatsApp.value += '*'
        else _constParticipantListFormattedForWhatsApp.value += '_'
        _constParticipantListFormattedForWhatsApp.value += el.presentParticipantParticipant.trim()

        _constParticipantList.value += ' (' + el.presentParticipantArrival + ')'
        _constParticipantListFormattedForWhatsApp.value += ' (' + el.presentParticipantArrival + ')'

        if (el.presentParticipantArrival !== '') _constParticipantListFormattedForWhatsApp.value += '*'

        if (this.isReservation(el.presentParticipantArrival, _doorOpeningTime)) {
          if (this.reservation !== '') this.reservation += ', '
          this.reservation += el.presentParticipantParticipant.trim()
        }

        if (el.presentParticipantAnnotations !== '') {
          _constParticipantList.value += ' (' + el.presentParticipantAnnotations.trim() + ')'
          if (el.presentParticipantArrival !== '') {
            _constParticipantListFormattedForWhatsApp.value += ' _(' + el.presentParticipantAnnotations.trim() + ')'
          } else {
            _constParticipantListFormattedForWhatsApp.value += ' (' + el.presentParticipantAnnotations.trim() + ')'
          }
        }

        if (el.presentParticipantReaction !== '') {
          const haveCardFrom = el.presentParticipantReaction.trim()
          el.presentParticipantReactionText = 'habe Karte von ' + haveCardFrom.trim()
          _constParticipantList.value += ', ' + el.presentParticipantReactionText.trim()

          if (el.presentParticipantArrival !== '' && el.presentParticipantAnnotations === '') {
            _constParticipantListFormattedForWhatsApp.value += '_'
          }

          _constParticipantListFormattedForWhatsApp.value += ', ' + el.presentParticipantReactionText.trim()

          if (el.presentParticipantArrival !== '' && el.presentParticipantAnnotations === '') {
            _constParticipantListFormattedForWhatsApp.value += '_'
          }
        } else {
          if (el.presentParticipantAnnotations !== '') {
            _constParticipantListFormattedForWhatsApp.value += '_'
          }
        }

        if (el.presentParticipantArrival !== '' && el.presentParticipantAnnotations !== '' && el.presentParticipantReactionText !== '') {
          _constParticipantListFormattedForWhatsApp.value += '_'
        }

        _constParticipantList.value += '\n'

        if (el.presentParticipantArrival === '') {
          _constParticipantListFormattedForWhatsApp.value += '_'
        }

        _constParticipantListFormattedForWhatsApp.value += '\n'
      })

      if (this.reservation !== '') this.reservation += ','

      const _standardText = (_constStandardTextFromTenant?.value ?? '')
        .replace('<HH>', parseInt(_doorOpeningTime.substring(0, 2) || '0'))
        .replace('<MM>', _doorOpeningTime.substring(3, 5) || '00')
        .replace('<WHO_RESERVES_PLACES>', this.reservation ?? '')

      _constAnnotationsMatchOriginal.value = _annotationsMatch
      _constAnnotationsMatch.value = _annotationsMatch
      _constAnnotationsMatch.value = _annotationsMatch.replace('<STANDARDTEXT>', _standardText).replace(',,', ',')
      _constAnnotationsMatch.value = _annotationsMatch.replace('<STANDARDTEXT>', _standardText).replace(',.', '.')
      if (_constAnnotationsMatch.value.substring(_constAnnotationsMatch.value.length - 1, _constAnnotationsMatch.value.length) === ',') {
        _constAnnotationsMatch.value = _constAnnotationsMatch.value.substring(0, _constAnnotationsMatch.value.length - 1) + '.'
      }

      this.ticketObject.forEach(el => {
        if (el.ticketAction === 'brauche Karte') _constTicketList.value += '??? an ' + el.ticketParticipant.trim()

        if (el.ticketAction === 'meine Karte ist frei') {
          _constTicketList.value += el.ticketParticipant.trim()

          if (el.ticketReaction === '') _constTicketList.value += ' an ???'
          else _constTicketList.value += ' an ' + el.ticketReaction.trim()
        }

        if (el.ticketAnnotations !== '') _constTicketList.value += ' (' + el.ticketAnnotations.trim() + ')'

        _constTicketList.value += '\n'
      })

      _constTicketAssignmentGivenElements.length = 0
      let i = 0
      this.ticketGivenObject.forEach(ticketGiven => {
        _constTicketAssignmentGivenElements[i] = ticketGiven.ticketGivenParticipant
        i++
      })

      _constTicketAssignmentRequiredElements.length = 0
      let j = 0
      this.ticketRequiredObject.forEach(ticketRequired => {
        _constTicketAssignmentRequiredElements[j] = ticketRequired.ticketRequiredParticipant
        j++
      })
    },

    setPresentParticipantObject (_participantId, _matchName, _participant, _participantAvatar, _participantAvatarIsCustomized, _participantImageURL, _arrival, _annotations, _action, _reaction) {
      this.presentParticipantObject.push({ presentParticipantParticipantId: _participantId, presentParticipantMatchName: _matchName, presentParticipantParticipant: _participant, presentParticipantParticipantAvatar: _participantAvatar, presentParticipantParticipantAvatarIsCustomized: _participantAvatarIsCustomized, presentParticipantParticipantImageURL: _participantImageURL, presentParticipantArrival: _arrival, presentParticipantAnnotations: _annotations, presentParticipantAction: _action, presentParticipantReaction: _reaction })
    },

    setTicketObject (_participantId, _participant, _arrival, _annotations, _action, _reaction) {
      this.ticketObject.push({ ticketParticipantId: _participantId, ticketParticipant: _participant, ticketArrival: _arrival, ticketAnnotations: _annotations, ticketAction: _action, ticketReaction: _reaction })
    },

    setTicketGivenObject (_participantId, _participant) {
      this.ticketGivenObject.push({ ticketGivenParticipantId: _participantId, ticketGivenParticipant: _participant })
    },

    setTicketRequiredObject (_participantId, _participant) {
      this.ticketRequiredObject.push({ ticketRequiredParticipantId: _participantId, ticketRequiredParticipant: _participant })
    },

    setTicketAssignedObject (_participantId, _participant) {
      this.ticketAssignedObject.push({ ticketAssignedParticipantId: _participantId, ticketAssignedParticipant: _participant })
    },

    setArrivalElements (_doorOpeningTime, _isEvent) {
      const hour = _doorOpeningTime.substring(0, 2)
      const minute = _doorOpeningTime.substring(3, 5)
      const minuteInterval = 15
      _constArrivalElements[1] = ''
      _constArrivalElements.splice(2, 10)

      if (_isEvent) {
        _constArrivalElements[2] = parseInt(hour).toString().padStart(2, '0') + ':' + parseInt(minute).toString().padStart(2, '0')
      } else {
        for (let index = 0; index <= 8; index++) {
          const _minutes = parseInt(minuteInterval * index)
          switch (minute) {
            case '00':
              if (_minutes === 0) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':00'
              if (_minutes === 15) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':15'
              if (_minutes === 30) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':30'
              if (_minutes === 45) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':45'
              if (_minutes === 60) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':00'
              if (_minutes === 75) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':15'
              if (_minutes === 90) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':30'
              if (_minutes === 105) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':45'
              if (_minutes === 120) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':00'
              break
            case '15':
              if (_minutes === 0) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':15'
              if (_minutes === 15) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':30'
              if (_minutes === 30) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':45'
              if (_minutes === 45) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':00'
              if (_minutes === 60) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':15'
              if (_minutes === 75) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':30'
              if (_minutes === 90) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':45'
              if (_minutes === 105) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':00'
              if (_minutes === 120) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':15'
              break
            case '30':
              if (_minutes === 0) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':30'
              if (_minutes === 15) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':45'
              if (_minutes === 30) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':00'
              if (_minutes === 45) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':15'
              if (_minutes === 60) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':30'
              if (_minutes === 75) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':45'
              if (_minutes === 90) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':00'
              if (_minutes === 105) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':15'
              if (_minutes === 120) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':30'
              break
            case '45':
              if (_minutes === 0) _constArrivalElements[index + 2] = parseInt(hour).toString().padStart(2, '0') + ':45'
              if (_minutes === 15) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':00'
              if (_minutes === 30) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':15'
              if (_minutes === 45) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':30'
              if (_minutes === 60) _constArrivalElements[index + 2] = (parseInt(hour) + 1).toString().padStart(2, '0') + ':45'
              if (_minutes === 75) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':00'
              if (_minutes === 90) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':15'
              if (_minutes === 105) _constArrivalElements[index + 2] = (parseInt(hour) + 2).toString().padStart(2, '0') + ':30'
              if (_minutes === 120) _constArrivalElements[index + 2] = (parseInt(hour).toString().padStart(2, '0') + 2) + ':45'
              break
            default:
              break
          }
        }
      }
    }

  }
}
</script>

<style lang="scss">
.header-image {
  height: 100%;
  z-index: -1;
  opacity: 0.2;
  filter: grayscale(100%);
}

.my-card {
  height: 350px;
  max-width: 500px;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.team-section, .event-section {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.team-img {
  flex: 1;
  max-height: 250px;
}

.event-img {
  width: 100%;
  max-height: 250px;
}

.bg-womenleague {
  background-color: #F9423A;
}
.bg-thirdleague {
  background-color: #20AE80;
}
.bg-awaygame {
  background-color: #D3D3D3;
}
.bg-event {
  background-color: #6FA8DC;
}
.bg-hated {
  background-color: #5A3E36;
}

.deck-container {
  position: relative;
  width: 100%;
  max-width: 500px;
  height: 350px;
}
.card-wrapper {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  transition: transform 0.2s ease, opacity 0.2s ease;
}
.deck-container-wrapper {
  position: relative;
  width: calc(100% - 32px);
  max-width: 760px;
  margin: 0 auto 24px;
}

.participant-control-rail {
  width: calc(100% - 32px);
  max-width: 760px;
  margin: 0 auto 14px;
  padding: 0;
}

.participant-control-rail .q-btn-dropdown {
  margin: 0;
}

.participant-deck-rail .deck-container {
  max-width: 500px;
  margin: 0 auto;
}

.participant-deck-rail .card-counter-dots {
  width: 100%;
  max-width: 500px;
  margin: 0 auto 8px;
}
.card-counter-dots {
  display: flex;
  gap: 4px;
  justify-content: center;
  margin-bottom: 8px;
}
.card-counter-dots span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #ccc;
}
.card-counter-dots span.active {
  background: var(--q-primary);
}

</style>
