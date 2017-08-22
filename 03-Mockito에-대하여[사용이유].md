#### Mockito 사용 이유       

현재 저희가 Mockito를 적용하려는 가장 큰 이유는 Layer를 독립적으로 Test하기 위함입니다. 조금더 자세히 보기위해 이전 코드를 가져오겠습니다.    
	
	@Before
	public void insert() {
		Category category = new Category();
		category.setName("영화");
		key = categoryService.insert(category);
	}

> Test 전 데이터를 insert하는 로직.     

	@Test
	public void select() {
		List<Category> categories = categoryService.selectList();
		int last = categories.size() - 1;
		long selectKey = categories.get(last).getId();
		Assert.assertThat(selectKey, is(key));
	}

> 데이터를 가져와 해당 값이 key와 일치하는지를 검증 

	@Test
	public void delete() {
		long index = categoryService.delete(key);
		Assert.assertThat(index, is((long)1));
	}
	
> delete 의 영향을 받은 key가 하나인지를 검증       


#### 작성한 Test 코드의 문제점         

해당 Test Case의 대표적인 문제점은 다음과 같습니다.     

	@Autowired
	CategoryService categoryService;      

1. Spring에 의존하고 있다는 점.
2. Service 계층이 독립적으로 Test가 이루어지고 있지 않다는점       
3. 그 외 문제점들 ... 

(1),(3)은 추후에 수정하도록하고, (2)는 Mockito를 사용함으로 독립적인 Test를 진행할 수 있습니다.      

> 이전코드는 Insert가 먼저 수행되고, select / delete를 test할 수 있었습니다.      
> Test 코드간 의존성이 발생되는 부분이기도 합니다.    

#### 수정된 코드

	@Mock
	CategoryDao categoryDao;

	@Test
	public void testInsert() {
		// given
		CategoryService categoryService = new CategoryServiceImpl();
		categoryService.setCategoryDao(categoryDao);

		// when
		Category category = new Category();
		category.setName("영화");
		categoryService.insert(category);

		// then
		verify(categoryDao).insert(category);
	}

	@Test
	public void testSelect() {
		// given
		CategoryService categoryService = new CategoryServiceImpl();
		categoryService.setCategoryDao(categoryDao);

		// when
		categoryService.selectList();

		// then
		verify(categoryDao).selectList();
	}

	@Test
	public void testDelete() {
		// given
		long key = 1;
		CategoryService categoryService = new CategoryServiceImpl();
		categoryService.setCategoryDao(categoryDao);

		// when
		categoryService.delete(key);

		// then
		verify(categoryDao).delete(key);
	}   

위와 같이 작성하면 Service를 독립적으로 Test할 수 있을 뿐더러, Insert와 Select/Delete간의 의존성도 사라집니다.     
추가적으로 SpringContext를 읽어오지 않아도 Test를 진행 할 수 있습니다.       
