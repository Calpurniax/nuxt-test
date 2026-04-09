<template>
  <div>
    <NuxtRouteAnnouncer />
     <header>
        <nav class="nav">
            <ul>
                <li><NuxtLink to="/about">About</NuxtLink></li>
                <li><NuxtLink to="/">Home</NuxtLink></li>
            </ul>
        </nav>
    </header>
    <NuxtPage />
  </div>
</template>
