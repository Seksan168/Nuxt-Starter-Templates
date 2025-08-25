<template>
  <aside
    class="fixed inset-y-0 left-0 w-64 bg-white dark:bg-gray-900 border-r border-gray-200 dark:border-gray-700 flex flex-col z-40"
  >
    <!-- App Title -->
    <div class="h-16 flex items-center px-4 border-b border-gray-200 dark:border-gray-700 flex-shrink-0">
      <h1 class="text-lg font-bold text-gray-900 dark:text-white">
        My App
      </h1>
    </div>

    <!-- Nav Links -->
    <nav class="flex-1 overflow-y-auto  space-y-1 border-b border-gray-200 dark:border-gray-700">
      <div class="flex flex-col space-y-3 px-2">
        <UButton
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          variant="ghost"
        color="neutral"
        class="w-full justify-starttext-left px-5"
        :icon="item.icon"
        :class="{ 'bg-gray-100 dark:bg-gray-800': $route.path === item.to }"
      >
        {{ item.label }}
      </UButton>
    </div>
    </nav>

    <!-- User/Profile Section -->
    <div class="p-4 border-t border-gray-200 dark:border-gray-700 flex-shrink-0">
      <UDropdown :items="userMenuItems" :popper="{ placement: 'top-start' }">
        <UButton
          variant="ghost"
          color="neutral"
          icon="i-heroicons-user-circle"
          class="w-full justify-start text-left"
        >
          Profile
        </UButton>
      </UDropdown>
    </div>
  </aside>
</template>

<script setup lang="ts">
interface NavItem {
  label: string
  to: string
  icon: string
}

interface UserMenuItem {
  label: string
  icon: string
  to?: string
  click?: () => void
}

const navItems: NavItem[] = [
  { label: 'Home', to: '/', icon: 'i-heroicons-home' },
  { label: 'Chat', to: '/chat', icon: 'i-heroicons-chat-bubble-left' },
  { label: 'Dashboard', to: '/dashboard', icon: 'i-heroicons-chart-bar' },
]

const handleLogout = () => {
  // Add your logout logic here
  console.log('Logout clicked')
  // Example: await $auth.logout()
  // Example: await navigateTo('/login')
}

const userMenuItems: UserMenuItem[][] = [
  [
    { 
      label: 'Settings', 
      icon: 'i-heroicons-cog-6-tooth', 
      to: '/settings' 
    },
    { 
      label: 'Logout', 
      icon: 'i-heroicons-arrow-right-on-rectangle',
      click: handleLogout
    }
  ]
]
</script>