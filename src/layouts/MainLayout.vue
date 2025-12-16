<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>

        <q-toolbar-title><a href="/" style="text-decoration: none; color: white;">PCB</a></q-toolbar-title>
          <q-tabs>
            <q-tab name="images" label="Images" />
            <q-tab name="videos" label="Videos" />
            <q-tab name="articles" label="Articles" />
          </q-tabs>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <q-page padding>
        <p v-for="n in 3" :key="n">
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Esse dolor tenetur temporibus exercitationem iure error qui suscipit, labore ad officia minima a quaerat odio assumenda. Eos sapiente dolores magni! Architecto.
          Lorem ipsum dolor sit, amet consectetur adipisicing elit. Perspiciatis eos numquam fugit at recusandae, vel autem sint exercitationem a amet. Tempora itaque ipsa id consequuntur mollitia facere ad error velit?
          Lorem ipsum dolor sit amet consectetur, adipisicing elit. Quas magni eius alias odio temporibus exercitationem eligendi in adipisci! Distinctio unde sint perspiciatis ullam numquam consectetur temporibus error omnis tempore magni?
        </p>
      </q-page>
    </q-page-container>

  </q-layout>
</template>
