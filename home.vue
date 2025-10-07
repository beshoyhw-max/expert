<template>
  <div class="find-expert-page">
    <div class="header">
      <div class="logo">
        <img
          src="xx"
          alt="expert community"
        />
      </div>
      <div class="navigation">
        <a href="#">首页</a>
        <a href="#" class="active">找专家</a>
      </div>
      <div class="user-actions">
        <a href="#" class="lang-switch">EN / CN</a>
        <button class="new-post-btn">发布</button>
      </div>
    </div>

    <div class="main-content">
      <div class="search-container">
        <input
          type="text"
          placeholder="搜索专家、技能或主题"
          class="search-input"
          v-model="searchQuery"
          @keyup.enter="searchExperts"
        />
        <button class="search-btn" @click="searchExperts">
          <span class="search-keyword">找专家</span>
        </button>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="loading-container">
        <div class="loader"></div>
        <p>加载中...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="error-container">
        <p class="error-message">{{ error }}</p>
        <button @click="fetchExperts" class="retry-btn">重试</button>
      </div>

      <!-- Dynamic Expert Grid -->
      <div v-else-if="paginatedExpertColumns.length > 0" class="expert-grid">
        <div
          class="expert-column"
          v-for="(column, columnIndex) in paginatedExpertColumns"
          :key="columnIndex"
        >
          <div class="card-list">
            <div class="category">{{ column.category }}</div>

            <div
              class="expert-card"
              v-for="(expert, expertIndex) in column.experts"
              :key="expert.id || expertIndex"
            >
              <div class="card-content">
                <!-- Left card content -->
                <div class="img-position">
                  <img :src="expert.expertPic" :alt="expert.name" />
                  <p class="expert-position">{{ expert.expertPos }}</p>
                </div>

                <!-- Right card content -->
                <div class="details-card-content">
                  <div class="name-id-contact">
                    <span class="expert-name-id"
                      >{{ expert.expertUserCn }}</span
                    >
                    <span class="expert-contact" @click="contactExpert(expert)">
                      <svg
                        viewBox="0 0 24 24"
                        xmlns="http://www.w3.org/2000/svg"
                        width="1.25vw"
                        height="1.25vw"
                        fill="none"
                      >
                        <rect width="1.25vw" height="1.25vw" x="0" y="0" />
                        <path
                          d="M11 19L11 15L18 15L18 11L22 11L22 19L19.5 19L18 20.5L16.5 19L11 19Z"
                          fill-rule="nonzero"
                          stroke="#808080"
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="1.5"
                        />
                        <path
                          d="M18 3L18 15L8.5 15L6.5 17L4.5 15L2 15L2 3L18 3Z"
                          fill-rule="nonzero"
                          stroke="#808080"
                          stroke-linecap="round"
                          stroke-linejoin="round"
                          stroke-width="1.5"
                        />
                        <path
                          d="M9.5 9L10 9"
                          stroke="#808080"
                          stroke-linecap="round"
                          stroke-width="1.5"
                        />
                        <path
                          d="M13 9L13.5 9"
                          stroke="#808080"
                          stroke-linecap="round"
                          stroke-width="1.5"
                        />
                        <path
                          d="M6 9L6.5 9"
                          stroke="#808080"
                          stroke-linecap="round"
                          stroke-width="1.5"
                        />
                      </svg>
                    </span>
                  </div>
                  <div class="department">{{ expert.expertDept }}</div>
                  <div class="expert-str">{{ expert.expertStr }}</div>
                </div>
              </div>
            </div>
          </div>
          <div class="pagination-controls" v-if="column.totalPages > 1">
            <button
              @click="prevPage(columnIndex)"
              :disabled="column.currentPage === 1"
              class="arrow-btn"
            >
              ‹
            </button>
            <span
              v-for="(page, index) in column.paginationNumbers"
              :key="index"
            >
              <button
                v-if="page !== '...'"
                @click="goToPage(columnIndex, page)"
                :class="{ 'active-page': page === column.currentPage }"
              >
                {{ page }}
              </button>
              <span v-else class="dots">{{ page }}</span>
            </span>
            <button
              @click="nextPage(columnIndex)"
              :disabled="column.currentPage === column.totalPages"
              class="arrow-btn"
            >
              ›
            </button>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-else class="empty-container">
        <p>暂无专家数据</p>
      </div>
    </div>
  </div>
</template>

<script>
  export default {
    name: 'App',
    data() {
      return {
        expertColumns: [],
        loading: false,
        error: null,
        apiUrl: 'xx', // Put your API endpoint here
        searchQuery: '' // Bound to search input
      }
    },
    computed: {
      paginatedExpertColumns() {
        const CARDS_PER_PAGE = 6;
        return this.expertColumns.map(column => {
          const start = (column.currentPage - 1) * CARDS_PER_PAGE;
          const end = column.currentPage * CARDS_PER_PAGE;
          return {
            ...column,
            experts: column.experts.slice(start, end),
            paginationNumbers: this.getPaginationNumbers(column.currentPage, column.totalPages)
          };
        });
      }
    },
    created() {
      // Fetch all experts on initial load
      this.fetchExperts();
    },
    methods: {
      async fetchExperts(useSearch = false) {
        this.loading = true;
        this.error = null;

        try {
          // Build params based on whether we're searching or getting all data
          const params = useSearch ? {
                      "expertCq1": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            },
            "expertPos": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            },
            "expertStr": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            },

            "expertCq2": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            },
            "expertDept": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            },
            "expertUserCn": {
              "OPERATOR": "LIKE",
              "OPERAND": `%${this.searchQuery}%`
            }
          } : {}; // Empty object gets all data

          const response = await fetch(this.apiUrl, {
            method: 'POST',
            credentials: 'include',
            headers: {
              'Content-Type': 'application/json'
            },
            body: JSON.stringify(params)
          });

          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
          }

          const data = await response.json();
          this.logApiData(data);
          this.expertColumns = this.processApiData(data);

        } catch (err) {
          this.error = err.message || '获取专家数据失败，请稍后重试';
        } finally {
          this.loading = false;
        }
      },

      searchExperts() {
        // Called when user clicks search button or presses Enter
        if (this.searchQuery.trim()) {
          this.fetchExperts(true); // Fetch with search params
        } else {
          this.fetchExperts(false); // Fetch all data if search is empty
        }
      },

      logApiData(data) {
        console.log('API response:', data);
        if (data.columns && data.columns.length > 0 &&
            data.columns[0].experts && data.columns[0].experts.length > 0) {
          console.log('First expert keys:', Object.keys(data.columns[0].experts[0]));
          console.log('First expert object:', data.columns[0].experts[0]);
        }
      },

      processApiData(data) {
        // Assuming `data` is the flat array of experts from your API
        if (!Array.isArray(data)) {
          // Handle cases where data might not be in the expected format
          return [];
        }

        const groupedByCategory = data.reduce((acc, expert) => {
          const category = expert.expertCategory;
          if (!acc[category]) {
            acc[category] = [];
          }
          acc[category].push(expert);
          return acc;
        }, {});

        // Transform the grouped data into the structure the template expects
        const CARDS_PER_PAGE = 6;
        return Object.keys(groupedByCategory).map(category => {
          const experts = groupedByCategory[category];
          return {
            category: category,
            experts: experts,
            currentPage: 1,
            totalPages: Math.ceil(experts.length / CARDS_PER_PAGE)
          };
        });
      },

      getPaginationNumbers(currentPage, totalPages) {
        const pages = [];
        const maxButtons = 3;

        if (totalPages <= maxButtons + 2) { // Show all pages if 5 or less
            return Array.from({length: totalPages}, (_, i) => i + 1);
        }

        let startPage;
        // Determine the starting page number
        if (currentPage <= 2) {
            startPage = 1;
        } else if (currentPage >= totalPages - 1) {
            startPage = totalPages - maxButtons + 1;
        } else {
            startPage = currentPage - 1;
        }

        // Add the main page numbers
        for (let i = 0; i < maxButtons; i++) {
            pages.push(startPage + i);
        }

        // Add '...' and the last page if necessary
        if (pages[pages.length - 1] < totalPages) {
            if (pages[pages.length - 1] < totalPages - 1) {
                pages.push('...');
            }
            pages.push(totalPages);
        }

        return pages;
      },

      contactExpert(expert) {
        console.log('Contacting expert:', expert);
      },

      prevPage(columnIndex) {
        if (this.expertColumns[columnIndex].currentPage > 1) {
          this.expertColumns[columnIndex].currentPage--;
        }
      },

      nextPage(columnIndex) {
        if (this.expertColumns[columnIndex].currentPage < this.expertColumns[columnIndex].totalPages) {
          this.expertColumns[columnIndex].currentPage++;
        }
      },

      goToPage(columnIndex, page) {
        if (typeof page === 'number') {
          this.expertColumns[columnIndex].currentPage = page;
        }
      },

      refreshData() {
        this.fetchExperts();
      }
    }
  }
</script>

<!-- Keep your existing styles -->

<style scoped>
  html{
    overflow-x: hidden !important;
  }
  body {
    overflow-x: hidden !important;
    margin : 0
  }
  .find-expert-page {
    font-family: Arial, Helvetica, sans-serif;
    position: relative;
    overflow-x: hidden;
  }

  .header {
      display: flex;
      justify-content: space-between;
      padding: .7vw;
      background-color: #fff;
      border-bottom: 0.1vw solid #e0e0e0;
      position: fixed;
      z-index: 999;
      width: 98vw;
      margin-top: -.62vw;
      align-items: center;
  }

  .logo {
    font-size: 1.8vw;
    font-weight: bold;
  }

  .logo img{
    width: 10vw;
    height: 4vw;
    margin-left: 1.5vw;
  }
  .navigation{
    display: flex;
    margin-top: .9vw;
  }

  .navigation a {
    margin: 0vw .5vw;
    text-decoration: none;
    color: #333;
    font-size: 1vw;
    font-weight: bold;
    padding-bottom: 0.1vw;
  }

  .navigation a.active {
    color: #d9534f;
    border-bottom: 0.2vw solid #d9534f;
  }

  .user-actions {
    display: flex;
    align-items: center;
    margin-right: 1.30vw;
  }

  .user-actions > * {
    margin-left: 1.5vw;
  }

  .new-post-btn {
    background-color: #E96E72;
    color: white;
    border: none;
    padding: .8vw 2vw;
    border-radius: 0.3vw;
    cursor: pointer;
    font-weight: bold;
    font-size: 0.9vw;
    margin-top: 0.8vw;
  }

  .lang-switch{
      text-decoration: none;
      color: #666;
      font-size: 0.9vw;
      margin-top: 1vw;
  }

  .main-content {
    padding: 3vw 2.5vw;
    background-color: #f8f9fa;
  }

  .search-container {
    display: flex;
    max-width: 47vw;
    margin: 5vw auto 3vw;
    border-radius: .5vw;
  }

  .search-input {
    flex-grow: 1;
    border: none !important;
    padding: 1vw 1.2vw 1vw 3vw;
    font-size: .9vw;
    outline: none !important;
    border-radius: .5vw 0vw 0vw .5vw;
    box-shadow: 0 0 1vw 0.3vw rgba(104, 70, 72, 0.2);
    background-repeat: no-repeat;
    background-size: 1.5vw 1.5vw;
    background-position: 0.8vw center;
    color: #808080;
  }

  .search-input:focus {
    outline: none !important;
    border: none !important;
  }
  .search-btn {
    border: none;
    background-color: #E96E72;
    color: white;
    padding: 0vw 1.5vw;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 0vw 0.4vw 0.4vw 0vw;
  }
  .search-btn  .search-keyword{
    font-size: .9vw ;
  }

  .loading-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 50vh;
    gap: 1.5vw;
  }

  .loader {
    border: 0.4vw solid #f3f3f3;
    border-top: 0.4vw solid #E96E72;
    border-radius: 50%;
    width: 3vw;
    height: 3vw;
    animation: spin 1s linear infinite;
  }

  @keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
  }

  .loading-container p {
    font-size: 1.2vw;
    color: #666;
  }

  .error-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 50vh;
    gap: 1.5vw;
  }

  .error-message {
    font-size: 1.2vw;
    color: #d9534f;
    text-align: center;
  }

  .retry-btn {
    background-color: #E96E72;
    color: white;
    border: none;
    padding: .8vw 2vw;
    border-radius: 0.3vw;
    cursor: pointer;
    font-weight: bold;
    font-size: 0.9vw;
  }

  .empty-container {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 50vh;
  }

  .empty-container p {
    font-size: 1.2vw;
    color: #999;
  }

  .expert-grid {
    display: flex;
    gap: 1.5vw;
  }

  .expert-column {
    flex: 1;
    min-width: 0;
    border-radius: .6vw;
    border: .05vw solid #ccc5c5;
    display: flex;
    flex-direction: column;
    position: relative;
  }
  .card-list {
    overflow-y: auto;
    padding: 0.8vw;
    flex-grow: 1;
  }
  .category{
      color: #E3E2E2;
      font-size: .73vw;
      background-color: #13598C;
      width: 3.8vw;
      text-align: center;
      padding: .3vw .1vw;
      border-radius: .26vw;
      position: absolute;
      z-index: 9;
      bottom: 0;
      right: 0;
      height: 1.7vw;
      left: -0.05vw;
      top: -.94vw;
  }
  .expert-card {
      border-radius: 0.3vw;
      padding: .3vw 0vw;
      position: relative;
      margin-top: .52vw;
  }

  .card-content{
    /* width: 10vw; */
    display: flex;
    gap: 0.5vw;
    justify-content: space-between;
  }
  .name-id-contact{
    display: flex;
    justify-content: space-between;
  }
  .expert-contact{
    cursor: pointer;
  }
  .expert-contact svg{
      margin-left: .52vw;
  }

  .img-position{
      width: 6vw;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
  }

  .img-position img{
    width: 3.5vw;
    height: 3.5vw;
    border-radius: 50%;
    object-fit: cover;
  }
  .expert-position{
    font-size: .62vw;
    color: #808080;
    margin: 0;
  }
  .details-card-content{
    width: 10vw;
    font-size: .62vw;
    color: #808080;
  }
  .department{
    margin-top: .83vw;
  }
  .expert-str{
    margin-top: 1.18vw;
    white-space: nowrap;
  }

  .pagination-controls {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 0.8vw 0;
      gap: 0.5vw;
      width: 13vw;
      margin: 0 auto;
  }

  .pagination-controls button {
  background-color: transparent;
      border: .05vw solid #ddd;
      color: #333;
      margin: 0 0.2vw;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background-color 0.2s, color 0.2s;
  }

  .pagination-controls button:hover:not(:disabled) {
    background-color: #f0f0f0;
  }

  .pagination-controls button.active-page {
    background-color: #E96E72;
    color: white;
    border-color: #E96E72;
  }

  .pagination-controls button:disabled {
    color: #ccc;
    cursor: not-allowed;
  }

  .pagination-controls .dots {
    display: inline-block;
    padding: 0 0.5vw;
    color: #999;
    font-size: 0.9vw;
    align-self: center;
  }
</style>