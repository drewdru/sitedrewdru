<i18n locale="en" lang="yaml" src="./locales/en.yml" />

<i18n locale="ru" lang="yaml" src="./locales/ru.yml" />

<template>
  <MotionCard>
    <div class="flex flex-col gap-4">
      <MDC :value="about" />
      <UCollapsible class="flex flex-col gap-2 w-full">
        <UButton
          class="group"
          :label="t('ViewFullSkillSet')"
          variant="soft"
          trailing-icon="i-lucide-chevron-down"
          :ui="{
            trailingIcon: 'group-data-[state=open]:rotate-180 transition-transform duration-200'
          }"
          block
        />
        <template #content>
          <LeftHeaderTable :data="skills" />
        </template>
      </UCollapsible>
    </div>
  </MotionCard>
</template>

<script setup lang="ts">
import type { TableRow } from '@nuxt/ui'

const { t } = useI18n()

defineProps({
  about: {
    type: String,
    default: ''
  }
})

const skills = computed(() => [
  { field: t('ProgrammingLanguages'), value: 'JavaScript, TypeScript, Python, C#, Go, Rust' },
  { field: t('Frontend'), value: 'Vue, Nuxt, React, Nextjs, Angular, Svelte, HTML, CSS, Bootstrap, Material, Tailwind, Sass, Less' },
  { field: t('Backend'), value: 'NodeJS, Express, Nestjs, ElysiaJS, FastApi, Django/DRF, Flask' },
  { field: t('Cloud'), value: 'AWS (Amplify, IAM, Cognito, VPC, Route 53, CloudFront, Lambda, S3, CloudWatch, EC2, EKS, ECR, KMS, ALB, SQS, SNS),  GCP, Azure' },
  { field: t('DBMSMQTTORM'), value: 'PostgreSQL, MongoDB, MySQL, Redis, RabbitMQ, Kafka, BullMQ, DynamoDB, Prisma, Drizzle, TypeORM, Sequalize, SqlAlchemy' },
  { field: t('OperatingSystems'), value: 'Linux, Windows' },
  { field: t('OtherTechnologies'), value: 'Docker, Kubernetes, Helm, Nginx, Git, WebRTC, SocketIO, gRPC, Anthropic, ChatGPT, Gemini, phi3, Llama, LlamaIndex, LangChain, ChromaDb, Langflow, Airflow, RAGAS, Optuna, Cohere, Ansible, OpenTelemetry, Grafana, Prometheus, Terraform' },
  { field: t('Languages'), value: 'Russian (Native), English (B2)' }
] as unknown as TableRow<{ field: string, value: string }>[])
</script>
