# Sora Home Core | Project update

Sora is a local-first home assistant in active development. The dashboard brings together chat, voice input, planning, shopping lists and notes. The memory editor lets users review information they chose to retain and edit one item per line. These notes are separate from scheduled reminders.

## Architecture and checks

A Next.js and React client written in TypeScript loads feature panels on demand. API routes separate profile, chat and memory data from the interface. Capacitor connects the web client to native Android capabilities.

The capture opened the memory editor with two synthetic notes. Existing test files include sora-contracts.test.mjs, sora-assistant-tools.test.mjs and sora-voice-actions.test.mjs.

## Project ownership and evidence

Eric leads the project and decides which features and designs to keep. Development includes AI-assisted coding. Individual lines and assets have no verified authorship breakdown here. AI assisted with this review, documentation and isolated browser capture.

The screenshots demonstrate client interaction with synthetic responses. Connection indicators reflect the fixture environment. No live model, tool execution, persistence or delivery was tested. The listed tests exist in the working tree and were not run for this handoff.
