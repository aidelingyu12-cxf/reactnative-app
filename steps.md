# 1) 新建项目（TypeScript）
npx create-expo-app@latest bookkeeping -t

cd bookkeeping

npx expo start

# UI 组件
expo install react-native-paper react-native-gesture-handler react-native-safe-area-context react-native-vector-icons

# Tailwind for RN
npm i nativewind tailwindcss
npx tailwindcss init



# UI 组件
expo install react-native-paper react-native-gesture-handler react-native-safe-area-context react-native-vector-icons

# Tailwind for RN
npm i nativewind tailwindcss
npx tailwindcss init

babel.config.js 增加插件：
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['nativewind/babel'],   // ← 新增
  };
};

tailwind.config.js（让 NativeWind 扫描到你的文件）：
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./app/**/*.{js,jsx,ts,tsx}', './src/**/*.{js,jsx,ts,tsx}'],
  theme: { extend: {} },
  plugins: [],
};
