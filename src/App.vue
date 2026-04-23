<template>
  <div class="min-h-screen bg-[#f0f5ff] p-4 font-sans text-gray-800">
    <!-- Grid Layout -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      
      <!-- 1. 报警统计 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">报警统计</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="p-4 flex-1 flex flex-col">
          <div class="grid grid-cols-2 gap-4 mb-4">
            <div class="bg-[#fff9e6] p-3 rounded flex items-center gap-3 border border-yellow-100 shadow-sm">
              <div class="bg-yellow-400 p-2.5 rounded text-white shadow-lg shadow-yellow-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-alert-triangle"><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><path d="M12 9v4"/><path d="M12 17h.01"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">报警总数</div>
                <div class="text-2xl font-black text-yellow-500 leading-none">30 <span class="text-xs font-medium text-gray-400 ml-1">次</span></div>
              </div>
            </div>
            <div class="bg-[#f5f0ff] p-3 rounded flex items-center gap-3 border border-purple-100 shadow-sm">
              <div class="bg-purple-500 p-2.5 rounded text-white shadow-lg shadow-purple-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-shield-check"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.5 3.8 17 5 19 5a1 1 0 0 1 1 1z"/><path d="m9 12 2 2 4-4"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">处置数</div>
                <div class="text-2xl font-black text-purple-500 leading-none">30 <span class="text-xs font-medium text-gray-400 ml-1">次</span></div>
              </div>
            </div>
          </div>
          <div ref="chart1" class="w-full h-48"></div>
        </div>
      </div>

      <!-- 2. 运行总览 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-activity"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">运行总览</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="p-4 flex-1 flex flex-col">
          <div class="grid grid-cols-2 gap-4 mb-4">
            <div class="bg-[#ebf5ff] p-3 rounded flex items-center gap-3 border border-blue-100 shadow-sm">
              <div class="bg-blue-600 p-2.5 rounded text-white shadow-lg shadow-blue-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-droplets"><path d="M7 16.3c2.2 0 4-1.8 4-4 0-3.3-4-6.3-4-6.3S3 9 3 12.3c0 2.2 1.8 4 4 4z"/><path d="M17 20.3c2.2 0 4-1.8 4-4 0-3.3-4-6.3-4-6.3S13 13 13 16.3c0 2.2 1.8 4 4 4z"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">取水量</div>
                <div class="text-xl font-black text-blue-600 leading-none">1222003 <span class="text-[10px] font-medium text-gray-400 ml-1">吨</span></div>
              </div>
            </div>
            <div class="bg-[#e6fff9] p-3 rounded flex items-center gap-3 border border-cyan-100 shadow-sm">
              <div class="bg-cyan-500 p-2.5 rounded text-white shadow-lg shadow-cyan-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-waves"><path d="M2 18s3-2 10-2 10 2 10 2"/><path d="M2 12s3-2 10-2 10 2 10 2"/><path d="M2 6s3-2 10-2 10 2 10 2"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">供水量</div>
                <div class="text-xl font-black text-cyan-600 leading-none">1222003 <span class="text-[10px] font-medium text-gray-400 ml-1">吨</span></div>
              </div>
            </div>
          </div>
          <div ref="chart2" class="w-full h-48"></div>
        </div>
      </div>

      <!-- 3. 指令看板 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-clock"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">指令看板</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="p-4 flex-1 flex flex-col">
          <div class="mb-4">
            <div class="flex justify-between items-center mb-1.5">
              <span class="text-[10px] font-bold text-blue-800 flex items-center gap-1">
                <span class="w-1 h-3 bg-cyan-400 rounded-full"></span> 执行成功率
              </span>
              <span class="text-blue-600 font-black text-2xl">75 <span class="text-[10px] font-normal text-gray-400">%</span></span>
            </div>
            <div class="w-full h-4 bg-blue-50 rounded-lg flex overflow-hidden border border-blue-100 p-0.5">
               <div v-for="i in 40" :key="i" :class="['flex-1', i <= 30 ? 'bg-blue-500' : 'bg-transparent', 'mr-0.5 last:mr-0 rounded-sm']"></div>
            </div>
          </div>
          <div ref="chart3" class="w-full h-48"></div>
        </div>
      </div>

      <!-- 4. 风险预警 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
              <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-shield-alert"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.5 3.8 17 5 19 5a1 1 0 0 1 1 1z"/><path d="M12 8v4"/><path d="M12 16h.01"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">风险预警</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="overflow-y-auto max-h-[300px]">
          <table class="w-full text-left text-[11px] border-collapse">
            <thead class="bg-[#f0f5ff] text-gray-500 sticky top-0">
              <tr>
                <th class="px-4 py-3 border-b border-blue-100 font-medium">设施名称</th>
                <th class="px-4 py-3 border-b border-blue-100 font-medium">风险因素</th>
                <th class="px-4 py-3 border-b border-blue-100 font-medium text-right">风险防范建议</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, idx) in tableData" :key="idx" class="hover:bg-blue-50/50 transition-colors">
                <td class="px-4 py-3 border-b border-blue-50 text-gray-600 font-medium">{{ item.name }}</td>
                <td class="px-4 py-3 border-b border-blue-50 text-gray-400">{{ item.risk }}</td>
                <td class="px-4 py-3 border-b border-blue-50 text-blue-600 text-right cursor-pointer hover:underline font-medium">及时关注查看</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- 5. 事件看板 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-text"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"/><path d="M14 2v4a2 2 0 0 0 2 2h4"/><path d="M10 9H8"/><path d="M16 13H8"/><path d="M16 17H8"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">事件看板</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="p-4 flex-1 flex flex-col">
          <div class="grid grid-cols-2 gap-4 mb-4">
            <div class="bg-[#fff4f4] p-3 rounded flex items-center gap-3 border border-red-50 shadow-sm">
              <div class="bg-red-500 p-2.5 rounded text-white shadow-lg shadow-red-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-alert-circle"><circle cx="12" cy="12" r="10"/><line x1="12" x2="12" y1="8" y2="12"/><line x1="12" x2="12.01" y1="16" y2="16"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">事件总数</div>
                <div class="text-2xl font-black text-red-500 leading-none flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
              </div>
            </div>
            <div class="bg-[#f0f7ff] p-3 rounded flex items-center gap-3 border border-blue-50 shadow-sm">
              <div class="bg-blue-600 p-2.5 rounded text-white shadow-lg shadow-blue-100">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-check-circle"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
              </div>
              <div class="flex-1">
                <div class="text-[10px] text-gray-500 font-medium whitespace-nowrap">处置数</div>
                <div class="text-2xl font-black text-blue-600 leading-none flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
              </div>
            </div>
          </div>
          <div ref="donutChart" class="w-full h-48"></div>
        </div>
      </div>

      <!-- 6. 热线看板 -->
      <div class="bg-white rounded-lg shadow-sm border border-blue-100 overflow-hidden flex flex-col">
        <div class="bg-gradient-to-r from-blue-50 to-white px-4 py-2 border-b border-blue-50 flex justify-between items-center">
          <div class="flex items-center gap-2">
            <div class="text-blue-500">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-phone"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
            </div>
            <span class="font-bold text-sm text-blue-900 leading-none">热线看板</span>
          </div>
          <div class="bg-white border border-blue-100 rounded px-2 py-1 text-[10px] flex items-center gap-1 cursor-pointer hover:bg-blue-50 transition-colors">
            <span>今日</span>
            <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calendar"><path d="M8 2v4"/><path d="M16 2v4"/><rect width="18" height="18" x="3" y="4" rx="2"/><path d="M3 10h18"/></svg>
          </div>
        </div>
        <div class="p-4 flex-1 grid grid-cols-2 gap-4">
          <div class="bg-[#f8fcff] rounded-xl p-4 flex flex-col items-center justify-center border border-blue-50 shadow-sm transition-transform hover:scale-[1.02] cursor-pointer">
             <div class="text-blue-600 font-black text-2xl flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
             <div class="text-[10px] text-gray-400 mb-4 font-bold uppercase tracking-wider">接单数</div>
             <div class="relative w-16 h-16 flex items-center justify-center">
                <div class="absolute inset-0 bg-blue-100 rounded-full blur-xl opacity-20"></div>
                <img src="https://cdn-icons-png.flaticon.com/512/5726/5726667.png" alt="icon" class="w-12 h-12 object-contain relative z-10" />
             </div>
          </div>
          <div class="bg-[#f8fcff] rounded-xl p-4 flex flex-col items-center justify-center border border-blue-50 shadow-sm transition-transform hover:scale-[1.02] cursor-pointer">
             <div class="text-blue-600 font-black text-2xl flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
             <div class="text-[10px] text-gray-400 mb-4 font-bold uppercase tracking-wider">转工单数</div>
             <div class="relative w-16 h-16 flex items-center justify-center">
                <div class="absolute inset-0 bg-cyan-100 rounded-full blur-xl opacity-20"></div>
                <img src="https://cdn-icons-png.flaticon.com/512/5726/5726673.png" alt="icon" class="w-12 h-12 object-contain relative z-10" />
             </div>
          </div>
          <div class="bg-[#f8fcff] rounded-xl p-4 flex flex-col items-center justify-center border border-blue-50 shadow-sm transition-transform hover:scale-[1.02] cursor-pointer">
             <div class="text-blue-600 font-black text-2xl flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
             <div class="text-[10px] text-gray-400 mb-4 font-bold uppercase tracking-wider">工单完成数</div>
             <div class="relative w-16 h-16 flex items-center justify-center">
                <div class="absolute inset-0 bg-purple-100 rounded-full blur-xl opacity-20"></div>
                <img src="https://cdn-icons-png.flaticon.com/512/5726/5726652.png" alt="icon" class="w-12 h-12 object-contain relative z-10" />
             </div>
          </div>
          <div class="bg-[#f8fcff] rounded-xl p-4 flex flex-col items-center justify-center border border-blue-50 shadow-sm transition-transform hover:scale-[1.02] cursor-pointer">
             <div class="text-blue-600 font-black text-2xl flex items-center gap-1">100 <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-move-up"><path d="M8 12l4-4 4 4"/><path d="M12 20V8"/></svg></div>
             <div class="text-[10px] text-gray-400 mb-4 font-bold uppercase tracking-wider">工单完成率</div>
             <div class="relative w-16 h-16 flex items-center justify-center">
                <div class="absolute inset-0 bg-yellow-100 rounded-full blur-xl opacity-20"></div>
                <img src="https://cdn-icons-png.flaticon.com/512/5726/5726661.png" alt="icon" class="w-12 h-12 object-contain relative z-10" />
             </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';
import * as echarts from 'echarts';

export default Vue.extend({
  data() {
    return {
      tableData: [
        { name: '甘沟仔压力点', risk: '监测值将达到阀值上限' },
        { name: '红旗水厂', risk: 'PH值低于下限' },
        { name: '红旗水厂', risk: '监测值将达到阀值上限' },
        { name: '红旗水厂', risk: 'PH值低于下限' },
        { name: '红旗水厂', risk: '监测值将达到阀值上限' },
        { name: '红旗水厂', risk: 'PH值低于下限' },
        { name: '红旗水厂', risk: '监测值将达到阀值上限' },
        { name: '红旗水厂', risk: 'PH值低于下限' },
        { name: '红旗水厂', risk: '监测值将达到阀值上限' },
        { name: '红旗水厂', risk: 'PH值低于下限' },
      ]
    };
  },
  mounted() {
    this.initChart1();
    this.initChart2();
    this.initChart3();
    this.initDonutChart();
    
    // Resize handling
    window.addEventListener('resize', this.resizeCharts);
  },
  beforeDestroy() {
    window.removeEventListener('resize', this.resizeCharts);
  },
  methods: {
    resizeCharts() {
      const charts = document.querySelectorAll('[ref]');
      charts.forEach(el => {
        const instance = echarts.getInstanceByDom(el as HTMLElement);
        if (instance) instance.resize();
      });
    },
    initChart1() {
      const chart = echarts.init(this.$refs.chart1 as HTMLElement);
      chart.setOption({
        grid: { top: 30, left: 30, right: 10, bottom: 20 },
        legend: { bottom: 0, right: 0, itemWidth: 10, itemHeight: 10, textStyle: { fontSize: 10, color: '#999' } },
        xAxis: { type: 'category', data: ['设备报警', '设备报警', '离线报警'], axisTick: { show: false }, axisLine: { lineStyle: { color: '#eee' } }, axisLabel: { fontSize: 10, color: '#999' } },
        yAxis: { type: 'value', min: 0, max: 50, splitLine: { lineStyle: { type: 'dashed', color: '#f0f0f0' } }, axisLabel: { fontSize: 10, color: '#999' } },
        series: [
          { name: '报警数', type: 'bar', data: [38, 38, 30], barWidth: 12, itemStyle: { color: '#f6c444', borderRadius: [2, 2, 0, 0] } },
          { name: '处置数', type: 'bar', data: [32, 32, 32], barWidth: 12, itemStyle: { color: '#8a4cf2', borderRadius: [2, 2, 0, 0] } }
        ]
      });
    },
    initChart2() {
      const chart = echarts.init(this.$refs.chart2 as HTMLElement);
      chart.setOption({
        grid: { top: 30, left: 30, right: 10, bottom: 20 },
        legend: { bottom: 0, right: 0, itemWidth: 10, itemHeight: 10, textStyle: { fontSize: 10, color: '#999' } },
        xAxis: { type: 'category', data: ['封江水厂', '封江水厂', '封江水厂'], axisTick: { show: false }, axisLine: { lineStyle: { color: '#eee' } }, axisLabel: { fontSize: 10, color: '#999' } },
        yAxis: { type: 'value', min: 0, max: 5000, splitLine: { lineStyle: { type: 'dashed', color: '#f0f0f0' } }, axisLabel: { fontSize: 10, color: '#999' } },
        series: [
          { name: '取水量', type: 'bar', data: [4000, 4000, 4000], barWidth: 12, itemStyle: { color: '#0066ff', borderRadius: [2, 2, 0, 0] } },
          { name: '供水量', type: 'bar', data: [3300, 3300, 3300], barWidth: 12, itemStyle: { color: '#00cc99', borderRadius: [2, 2, 0, 0] } }
        ]
      });
    },
    initChart3() {
      const chart = echarts.init(this.$refs.chart3 as HTMLElement);
      chart.setOption({
        grid: { top: 30, left: 30, right: 10, bottom: 20 },
        xAxis: { type: 'category', data: ['升压', '升压', '升压', '停泵'], axisTick: { show: false }, axisLine: { lineStyle: { color: '#eee' } }, axisLabel: { fontSize: 10, color: '#999' } },
        yAxis: { type: 'value', min: 0, max: 50, splitLine: { lineStyle: { type: 'dashed', color: '#f0f0f0' } }, axisLabel: { fontSize: 10, color: '#999' } },
        series: [
          { type: 'bar', data: [20, 31, 21, 28], barWidth: 12, itemStyle: { color: '#0066ff', borderRadius: [2, 2, 0, 0] } }
        ]
      });
    },
    initDonutChart() {
      const chart = echarts.init(this.$refs.donutChart as HTMLElement);
      chart.setOption({
        tooltip: { trigger: 'item' },
        legend: { bottom: 0, left: 'center', itemWidth: 8, itemHeight: 8, textStyle: { fontSize: 10, color: '#999' } },
        series: [{
          name: '事件分布',
          type: 'pie',
          radius: ['45%', '70%'],
          center: ['50%', '42%'],
          avoidLabelOverlap: true,
          label: { show: true, position: 'outside', formatter: '{b}\n{d}%', fontSize: 9, color: '#666' },
          labelLine: { length: 8, length2: 5 },
          data: [
            { value: 10, name: '标签名 10%', itemStyle: { color: '#8a4cf2' } },
            { value: 30, name: '标签名 30%', itemStyle: { color: '#0066ff' } },
            { value: 30, name: '标签名 30%', itemStyle: { color: '#00cc99' } },
            { value: 20, name: '标签名 20%', itemStyle: { color: '#f6c444' } },
            { value: 10, name: '标签名 10%', itemStyle: { color: '#ff4444' } }
          ],
          graphic: {
            elements: [
              {
                type: 'text',
                left: 'center',
                top: '35%',
                style: {
                  text: '总计',
                  textAlign: 'center',
                  fill: '#999',
                  fontSize: 10
                }
              },
              {
                type: 'text',
                left: 'center',
                top: '46%',
                style: {
                  text: '1000',
                  textAlign: 'center',
                  fill: '#333',
                  fontSize: 16,
                  fontWeight: 'bold'
                }
              }
            ]
          }
        }]
      });
    }
  }
});
</script>

<style>
/* Custom shadows and layout adjustments for 1:1 feel */
.shadow-lg {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.leading-none {
  line-height: 1;
}

/* Scrollbar styling for the table */
.overflow-y-auto::-webkit-scrollbar {
  width: 4px;
}
.overflow-y-auto::-webkit-scrollbar-track {
  background: transparent;
}
.overflow-y-auto::-webkit-scrollbar-thumb {
  background: #e5eefd;
  border-radius: 10px;
}
.overflow-y-auto::-webkit-scrollbar-thumb:hover {
  background: #cbdcfd;
}
</style>
