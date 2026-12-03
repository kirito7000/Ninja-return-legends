name: Rappel bump

on:
  schedule:
    - cron: "7,22,37,52 * * * *"   # filet de sécurité ; le déclencheur principal est cron-job.org
  workflow_dispatch:
    inputs:
      debug:
        description: "Test : afficher ce que le bot lit dans le salon (ne poste rien dans le salon bump)"
        type: boolean
        default: false
      force:
        description: "Test : poster le rappel maintenant, même si ce n'est pas l'heure"
        type: boolean
        default: false

permissions:
  contents: write

concurrency:
  group: bump-reminder
  cancel-in-progress: false

jobs:
  remind:
    runs-on: ubuntu-latest
    timeout-minutes: 5   # une exécution bloquée est coupée au bout de 5 min au lieu d'empêcher les suivantes
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Envoyer le rappel si c'est l'heure
        env:
          BUMP_WEBHOOK_URL: ${{ secrets.BUMP_WEBHOOK_URL }}
          BUMP_ROLE_ID: ${{ secrets.BUMP_ROLE_ID }}
          BUMP_COMMAND_ID: ${{ secrets.BUMP_COMMAND_ID }}
          BUMP_INTERVAL_MIN: ${{ secrets.BUMP_INTERVAL_MIN }}
          BUMP_QUIET_FROM: ${{ secrets.BUMP_QUIET_FROM }}
          BUMP_QUIET_TO: ${{ secrets.BUMP_QUIET_TO }}
          BUMP_DELETE_PREVIOUS: ${{ secrets.BUMP_DELETE_PREVIOUS }}
          LOG_WEBHOOK_URL: ${{ secrets.BUMP_LOG_WEBHOOK_URL || secrets.LOG_WEBHOOK_URL }}
          BUMP_LOG_EVERY_CHECK: ${{ secrets.BUMP_LOG_EVERY_CHECK }}
          BUMP_LOG_LINK: ${{ secrets.BUMP_LOG_LINK }}
          NOTIFY_USER_ID: ${{ secrets.NOTIFY_USER_ID }}
          DISCORD_BOT_TOKEN: ${{ secrets.DISCORD_BOT_TOKEN }}
          BUMP_CHANNEL_ID: ${{ secrets.BUMP_CHANNEL_ID }}
          DISBOARD_BOT_ID: ${{ secrets.DISBOARD_BOT_ID }}
          BUMP_AFTER_BUMP_MIN: ${{ secrets.BUMP_AFTER_BUMP_MIN }}
          BUMP_SUCCESS_TEXT: ${{ secrets.BUMP_SUCCESS_TEXT }}
        run: python3 bump_reminder.py ${{ inputs.debug && '--debug' || '' }} ${{ inputs.force && '--force' || '' }}

      - name: Sauvegarder l'état (dernier rappel, dernier bump)
        run: |
          if [ -n "$(git status --porcelain bump_state.json)" ]; then
            git config user.name "bump-reminder"
            git config user.email "bump-reminder@users.noreply.github.com"
            git add bump_state.json
            git commit -m "État du rappel de bump"
            git push
          fi
