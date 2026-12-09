<template>
  <PageHeader :title="t(T.title)">
    <template #kicker><RouterLink to="/">nitocode</RouterLink> / {{ t(T.kicker) }}</template>
  </PageHeader>
  <main id="main" class="page legal" tabindex="-1">
    <section aria-labelledby="legal-publisher">
      <h2 id="legal-publisher">{{ t(T.publisher) }}</h2>
      <p>{{ t(T.publisherText) }}</p>
      <dl>
        <dt>{{ t(T.company) }}</dt>
        <dd>Blanchard NITOUMBI, {{ t(T.soleTrader) }}</dd>
        <dt>{{ t(T.tradeName) }}</dt>
        <dd>Nitocode</dd>
        <dt>SIRET</dt>
        <dd>108 833 484 00018</dd>
        <dt>{{ t(T.address) }}</dt>
        <dd>61 rue de Lyon, 75012 Paris, France</dd>
      </dl>
    </section>

    <section aria-labelledby="legal-director">
      <h2 id="legal-director">{{ t(T.director) }}</h2>
      <p>Blanchard NITOUMBI</p>
    </section>

    <section aria-labelledby="legal-contact">
      <h2 id="legal-contact">{{ t(T.contact) }}</h2>
      <p>{{ t(T.email) }} <a href="mailto:dev@nitocode.com">dev@nitocode.com</a></p>
    </section>

    <section aria-labelledby="legal-hosting">
      <h2 id="legal-hosting">{{ t(T.hosting) }}</h2>
      <p>{{ t(T.hostingText) }}</p>
    </section>

    <section aria-labelledby="legal-ip">
      <h2 id="legal-ip">{{ t(T.ip) }}</h2>
      <p>{{ t(T.ipText) }}</p>
    </section>

    <section aria-labelledby="legal-data">
      <h2 id="legal-data">{{ t(T.data) }}</h2>
      <p>{{ t(T.dataText) }}</p>
      <p>{{ t(T.dataThirdParties) }}</p>
      <p>{{ t(T.dataRights) }} <a href="mailto:dev@nitocode.com">dev@nitocode.com</a>.</p>
    </section>
  </main>
  <SiteFooter />
</template>

<script setup>
import PageHeader from '../components/PageHeader.vue'
import SiteFooter from '../components/SiteFooter.vue'
import { t } from '../i18n.js'
import { usePage } from '../head.js'

const T = {
  title: { fr: 'Mentions légales', en: 'Legal notice' },
  kicker: { fr: 'mentions-légales', en: 'legal-notice' },
  publisher: { fr: 'Éditeur du site', en: 'Publisher' },
  publisherText: {
    fr: 'Le site nitocode.com est édité par l’entreprise individuelle Blanchard NITOUMBI, sous le nom commercial Nitocode.',
    en: 'The nitocode.com website is published by Blanchard NITOUMBI, a French sole trader (entreprise individuelle), under the trade name Nitocode.',
  },
  company: { fr: 'Entreprise', en: 'Business' },
  soleTrader: { fr: 'entreprise individuelle', en: 'sole trader' },
  tradeName: { fr: 'Nom commercial', en: 'Trade name' },
  address: { fr: 'Siège', en: 'Registered office' },
  director: { fr: 'Directeur de la publication', en: 'Publication director' },
  contact: { fr: 'Contact', en: 'Contact' },
  email: { fr: 'E-mail :', en: 'Email:' },
  hosting: { fr: 'Hébergement', en: 'Hosting' },
  hostingText: {
    fr: 'Le site est hébergé par GitHub Inc. (GitHub Pages), 88 Colin P Kelly Jr. Street, San Francisco, Californie 94107, États-Unis.',
    en: 'The website is hosted by GitHub Inc. (GitHub Pages), 88 Colin P Kelly Jr. Street, San Francisco, California 94107, United States.',
  },
  ip: { fr: 'Propriété intellectuelle', en: 'Intellectual property' },
  ipText: {
    fr: 'Le nom Nitocode, les logos, les illustrations en pixel art et les textes de ce site sont la propriété de l’éditeur. Toute reproduction ou réutilisation sans autorisation écrite est interdite. Les noms et marques de tiers cités restent la propriété de leurs détenteurs.',
    en: 'The Nitocode name, logos, pixel art illustrations and texts on this website belong to the publisher. Any reproduction or reuse without written permission is prohibited. Third-party names and trademarks mentioned remain the property of their owners.',
  },
  data: { fr: 'Données personnelles', en: 'Personal data' },
  dataText: {
    fr: 'Ce site ne dépose aucun cookie, ne contient aucun outil de mesure d’audience ni de publicité et ne collecte aucune donnée personnelle. Seule la langue choisie (FR ou EN) est mémorisée dans votre navigateur, sans jamais nous être transmise.',
    en: 'This website sets no cookies, has no analytics or advertising tools and collects no personal data. Only your chosen language (FR or EN) is stored in your browser, and it is never sent to us.',
  },
  dataThirdParties: {
    fr: 'Comme tout site web, l’hébergeur (GitHub) et le service de polices (Google Fonts) reçoivent techniquement l’adresse IP de votre appareil pour vous envoyer les pages et les polices.',
    en: 'Like any website, the host (GitHub) and the font service (Google Fonts) technically receive your device’s IP address in order to deliver the pages and fonts.',
  },
  dataRights: {
    fr: 'Pour toute question sur vos données, écrivez à',
    en: 'For any question about your data, write to',
  },
}

usePage({
  title: T.title,
  description: {
    fr: 'Mentions légales de nitocode.com : éditeur, directeur de la publication, contact et hébergement.',
    en: 'Legal notice of nitocode.com: publisher, publication director, contact and hosting.',
  },
  path: '/mentions-legales/',
})
</script>

<style>
.legal { padding-top: 16px; padding-bottom: 32px; }
.legal section { padding: 36px 0 0; max-width: 46em; }
.legal h2 { font-size: 24px; margin-bottom: 18px; }
.legal p { margin: 0 0 12px; }
.legal a { color: var(--purple); }
.legal a:hover { color: var(--paper); }
.legal dl { display: grid; grid-template-columns: max-content 1fr; gap: 6px 24px; margin: 18px 0 0; padding: 18px 20px;
            background: var(--panel); box-shadow: 6px 6px 0 #000; }
.legal dt { font: 16px/1.6 var(--mono); color: var(--grey); }
.legal dd { margin: 0; color: var(--paper); }
@media (max-width: 520px) {
  .legal dl { grid-template-columns: 1fr; gap: 0; }
  .legal dd { margin-bottom: 10px; }
}
</style>
