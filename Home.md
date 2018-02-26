Welcome to the testngLearning wiki!


package com.testng.single;

import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.concurrent.TimeUnit;
import java.util.stream.Collectors;

import org.openqa.selenium.By;
import org.openqa.selenium.JavascriptExecutor;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.Select;
import org.testng.Assert;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

public class Guru99TestCasesTestNG {

	WebDriver driver;
	String baseUrl = "http://live.guru99.com/";

	@BeforeClass
	public void setup() {
		System.out.println("inside setup");
		System.setProperty("webdriver.firefox.bin",
				"/home/priya/softwares/firefox/firefox");
		driver = new FirefoxDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(60, TimeUnit.SECONDS);

	}

	public static String email = "";

	// @Test
	public void testcase01() {
		// Assert.assertEquals(1, 1);
		// load url
		driver.get(baseUrl);
		// verify home page title
		String expetedHomePageTitle = "Home page";
		Assert.assertTrue(expetedHomePageTitle.equals(driver.getTitle()),
				"Home page title verification failed");
		// click on mobile menu
		driver.findElement(By.linkText("MOBILE")).click();
		// verify mobile page title
		String expectedMobilePageTitle = "Mobile";
		Assert.assertTrue(expectedMobilePageTitle.equals(driver.getTitle()),
				"MObile page title verification failed");
		// select sort by Name as option
		Select select = new Select(driver.findElement(By
				.xpath("//select[@title='Sort By']")));
		select.selectByVisibleText("Name");
		// verify sorting
		List<String> expectedPhoneNames = new ArrayList();
		expectedPhoneNames.add("IPhone");
		expectedPhoneNames.add("Samsung Galaxy");
		expectedPhoneNames.add("Sony Xperia");
		List<WebElement> phoneElements = driver.findElements(By
				.xpath("//h2[@class='product-name']/a"));
		List<String> actualPhoneNames = phoneElements.stream()
				.map(phone -> phone.getText()).collect(Collectors.toList());
		Assert.assertTrue(
				expectedPhoneNames.size() == actualPhoneNames.size(),
				"expected and actual phone size varies"
						+ actualPhoneNames.size());
		int i = 0;
		for (String expectedName : expectedPhoneNames) {
			String actualName = actualPhoneNames.get(i++);
			Assert.assertTrue(expectedName.toUpperCase().equals(actualName),
					"Sort by name failed expected: " + expectedName
							+ "but actual: " + actualName);
		}
	}

	// @Test
	public void tc02() {
		String expectedPriceasPerTestCase = "$100.00";
		// load url
		driver.get(baseUrl);
		// click on mobile menu
		driver.findElement(By.linkText("MOBILE")).click();
		// cost of xperia in mobile list page
		String xperiaCostInListPage = driver
				.findElement(
						By.xpath("//a[@title='Sony Xperia']/parent::h2//following-sibling::div[@class='price-box']//span[@class='price']"))
				.getText();
		// verify if its 100$ in list page
		Assert.assertTrue(
				expectedPriceasPerTestCase.equals(xperiaCostInListPage),
				"xperia cost is not matching in list page testcase price expected: "
						+ expectedPriceasPerTestCase + " but found "
						+ xperiaCostInListPage);
		// click on sony xperia mobile
		driver.findElement(By.xpath("//a[@title='Xperia']")).click();
		// verify sony xperia page loaded
		String expectedXperiaDetailPageTitle = "Sony Xperia - Mobile";
		Assert.assertTrue(
				expectedXperiaDetailPageTitle.equals(driver.getTitle()),
				"Xperia Detail Page not loaded. Expected title");
		// cost from xperia detailpage
		String xperiaCostInDetailPage = driver.findElement(
				By.xpath("//span[@class='price']")).getText();
		// verify if its 100$ in detail page
		Assert.assertTrue(
				expectedPriceasPerTestCase.equals(xperiaCostInDetailPage),
				"xperia cost is not matching in detail page  testcase price expected: "
						+ expectedPriceasPerTestCase + " but found "
						+ xperiaCostInListPage);
		// verify detail and list page matches
		Assert.assertTrue(
				xperiaCostInListPage.equals(xperiaCostInDetailPage),
				"xperia cost in detail page  is not matching as per ist page  expected price in detail: "
						+ xperiaCostInDetailPage
						+ " but found in list page: "
						+ xperiaCostInListPage);
	}

	// @Test
	public void test03() {
		// load url
		driver.get(baseUrl);
		// click on mobile menu
		driver.findElement(By.linkText("MOBILE")).click();
		// click on add to cart for xperia
		driver.findElement(
				By.xpath("//a[@title='Sony Xperia']/parent::h2//following-sibling::div[@class='actions']//button[@title='Add to Cart']"))
				.click();
		// add qty
		driver.findElement(
				By.xpath("//h2/a[text()='Sony Xperia']/ancestor::td/parent::tr//td[@class='product-cart-actions']//input"))
				.sendKeys("1000");
		// add qty click update
		driver.findElement(
				By.xpath("//h2/a[text()='Sony Xperia']/ancestor::td/parent::tr//td[@class='product-cart-actions']//button[@title='Update']"))
				.click();
		String errorMsg1 = "Some of the products cannot be ordered in requested quantity.";

		String actualErrorMsg1 = driver.findElement(
				By.xpath("//li[@class='error-msg']//span")).getText();
		Assert.assertTrue(errorMsg1.equals(actualErrorMsg1),
				"Generic Error msg for quantity exceeded is not matching: expected: "
						+ errorMsg1 + " but found " + actualErrorMsg1);

		String expectedItemErrorMsg = "* The maximum quantity allowed for purchase is 500.";
		String actualItemErrorMsg = driver
				.findElement(By.xpath("//p[@class='item-msg error']"))
				.getText().trim();
		Assert.assertTrue(expectedItemErrorMsg.equals(actualItemErrorMsg),
				"Item error msg is failed, expected: " + expectedItemErrorMsg
						+ " but found: " + actualItemErrorMsg);

		// home cart empty
		driver.findElement(By.xpath(".//button[@id='empty_cart_button']"))
				.click();

		String expectedShoppingCartEmptyMsg = "Shopping Cart is Empty";
		String actualShoppingCartEmptyMsg = driver
				.findElement(By.xpath("//h1")).getText();
		Assert.assertTrue(expectedShoppingCartEmptyMsg
				.equalsIgnoreCase(actualShoppingCartEmptyMsg),
				"empty shop cart msg is not correct expected: "
						+ expectedShoppingCartEmptyMsg + " but found: "
						+ actualShoppingCartEmptyMsg);

		// cart is empty
		JavascriptExecutor js = (JavascriptExecutor) driver;
		WebElement element = driver
				.findElement(By
						.xpath("//span[text()='Cart']/following-sibling::span[@class='count']"));
		js.executeScript("arguments[0].style.display='block'", element);
		String cartCount = driver
				.findElement(
						By.xpath("//span[text()='Cart']/following-sibling::span[@class='count']"))
				.getText();
		Assert.assertTrue(cartCount.equals("0"),
				"empty shop cart failed expected count 0 but found: "
						+ cartCount);
	}

	// @Test
	public void test04() {

		// load url
		driver.get(baseUrl);
		// click on mobile menu
		driver.findElement(By.linkText("MOBILE")).click();
		driver.findElement(
				By.xpath("//h2/a[text()='Sony Xperia']/parent::h2/following-sibling::div[@class='actions']//li//a[text()='Add to Compare']"))
				.click();
		String expectedXperiaComparisionMsg = "The product Sony Xperia has been added to comparison list.";
		String actualCXperiaComparisionMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(expectedXperiaComparisionMsg
				.equalsIgnoreCase(actualCXperiaComparisionMsg),
				"xperia not added to compare");
		driver.findElement(
				By.xpath("//h2/a[text()='IPhone']/parent::h2/following-sibling::div[@class='actions']//li//a[text()='Add to Compare']"))
				.click();
		String expectedIphoneComparisionMsg = "The product Iphone has been added to comparison list.";
		String actualIphoneComparisionMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(expectedXperiaComparisionMsg
				.equalsIgnoreCase(actualCXperiaComparisionMsg),
				"iphone not added to compare");

		String parentHandle = driver.getWindowHandle();

		// cclick cmpare
		driver.findElement(By.xpath("//button[@title='Compare']")).click();
		// verify poups
		Set<String> popups = driver.getWindowHandles();
		boolean popFound = false;
		for (String popupWindow : popups) {
			driver.switchTo().window(popupWindow);
			String expectedTitle = "Products Comparison List - Magento Commerce";
			if (expectedTitle.equals(driver.getTitle())) {
				Assert.assertTrue(
						driver.findElement(
								By.xpath("//a[@title='Sony Xperia']/parent::h2//a"))
								.getText().equalsIgnoreCase("Sony Xperia"),
						"comparision page doesnt have xperia ");
				Assert.assertTrue(
						driver.findElement(
								By.xpath("//a[@title='IPhone']/parent::h2//a"))
								.getText().equalsIgnoreCase("IPhone"),
						"comparision page doesnt have Iphone");
				driver.findElement(By.xpath("//button[@title='Close Window']"))
						.click();
				Assert.assertTrue(driver.getWindowHandles().size() == 1,
						"pop up not closed");
				popFound = true;
				break;
			}
		}
		driver.switchTo().window(parentHandle);
		Assert.assertTrue(popFound == true, "popup for comparision ");

	}

	//@Test
	public void test05() {
		// load url
		driver.get(baseUrl);
		// click account link
		driver.findElement(By.xpath("//span[text()='Account']/parent::a"))
				.click();
		// click register link
		driver.findElement(By.linkText("Register")).click();
		// enter registration details
		driver.findElement(By.id("firstname")).sendKeys("qwerty");
		driver.findElement(By.id("lastname")).sendKeys("lastname");

		// bu@sharklasers.com qwerty1@ user credentials
		email = "bu" + System.currentTimeMillis() + "@sharklasers.com";
		driver.findElement(By.id("email_address")).sendKeys(email);
		driver.findElement(By.id("password")).sendKeys("qwerty1@");
		driver.findElement(By.id("confirmation")).sendKeys("qwerty1@");
		driver.findElement(By.xpath("//button[@title='Register']")).click();
		String expectedAccountMsg = "Thank you for registering with Main Website Store.";
		String actualAccountMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(
				expectedAccountMsg.equalsIgnoreCase(actualAccountMsg),
				"user not registered");
		System.out.println();
		// TV link
		driver.findElement(By.xpath("//a[text()='TV']")).click();
		// add LG LCD to wish list
		driver.findElement(
				By.xpath("//a[text()='LG LCD']/parent::h2/parent::div//div[@class='actions']//a[text()='Add to Wishlist']"))
				.click();
		String expectedWishListMsg = "LG LCD has been added to your wishlist.";
		String actualWishListMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(actualWishListMsg.contains(expectedWishListMsg),
				"wishlist msg is not available: " + actualWishListMsg);
		// share wishlist
		driver.findElement(By.xpath("//button[@title='Share Wishlist']"))
				.click();
		driver.findElement(By.xpath("//textarea[@id='email_address']"))
				.sendKeys("otlkmtfi@sharklasers.com");
		driver.findElement(By.xpath("//button[@title='Share Wishlist']"))
				.click();
		String expectedShareListMsg = "Your Wishlist has been shared.";
		String actualShareListMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(actualShareListMsg.contains(expectedShareListMsg),
				"share wishlist msg is not available: " + actualShareListMsg);
		driver.findElement(By.xpath("//span[text()='Account']/parent::a"))
				.click();
		// click login link
		driver.findElement(By.linkText("Log Out")).click();

	}

	//@Test/*(dependsOnMethods = { "test05" })*/
	public void tc06() {
		email="bu1519498364568@sharklasers.com";
		// load url
		driver.get(baseUrl);
		// click account link
		driver.findElement(By.xpath("//span[text()='Account']/parent::a"))
				.click();
		// click login link
		driver.findElement(By.linkText("Log In")).click();
		// log in
		driver.findElement(By.id("email")).sendKeys(email);
		driver.findElement(By.id("pass")).sendKeys("qwerty1@");
		driver.findElement(By.name("send")).click();
		// click my wishlist link
		driver.findElement(By.linkText("MY WISHLIST")).click();
		// add to cart
		driver.findElement(By.xpath("//button[@title='Add to Cart']")).click();
		String expectedAddTocartMsg = "LG LCD was added to your shopping cart.";
		String actualAddToCartMsg = driver.findElement(
				By.xpath("//li[@class='success-msg']//span")).getText();
		Assert.assertTrue(actualAddToCartMsg.contains(expectedAddTocartMsg),
				"add to cart from wishlist msg is not available: "
						+ actualAddToCartMsg);
		// click proceed to checkout
		
		driver.findElement(By.xpath("//button[@title='Proceed to Checkout']"))
				.click();
		//driver.findElement(By.xpath("//button[@title='Continue']")).click();
		// billing info
		driver.findElement(By.xpath("//input[@title='Street Address']"))
				.sendKeys("ABC");
		driver.findElement(By.xpath("//input[@title='City']")).sendKeys(
				"New York");
		Select state = new Select(driver.findElement(By
				.xpath("//select[@title='State/Province']")));
		state.selectByVisibleText("New York");
		// .sendKeys("ABC");
		driver.findElement(By.xpath("//input[@title='Zip']")).sendKeys("542896");
		Select country = new Select(driver.findElement(By
				.xpath("//select[@title='Country']")));
		country.selectByVisibleText("United States");
		driver.findElement(By.xpath("//input[@title='Telephone']")).sendKeys(
				"12345678");

		// continue in shipping
		driver.findElement(By.xpath("//button[@title='Continue']")).click();
		// continue to shipping
		if(driver.findElement(
				By.xpath("//div[@id='shipping-method-buttons-container']//button")).isDisplayed()) {
			driver.findElement(
					By.xpath("//div[@id='shipping-method-buttons-container']//button")).click();
		}
		//driver.findElement(By.xpath("//button[@title='Continue']")).click();
		// payent slect mo
		driver.findElement(By.xpath("//input[@title='Check / Money order']"))
				.click();
		driver.findElement(
				By.xpath("//div[@id='payment-buttons-container']//button")).click();
		// click place order
		driver.findElement(By.xpath("//button[@title='Place Order']")).click();
		// get order number
		String expectedOrderMsg = "Your order has been received.";
		String actualOrderMsg = driver.findElement(By.xpath("//h1")).getText();
		Assert.assertTrue(expectedOrderMsg.equalsIgnoreCase(actualOrderMsg),
				"Order success page not found");
		String orderNum = driver.findElement(
				By.xpath("//p[contains(text(),'Your order')]//a")).getText();
		System.out.println(orderNum);
	}
	//@Test/*(dependsOnMethods = { "tc06" })*/
	public void tc07() {
	
		email="bu1519498364568@sharklasers.com";
		// load url
		driver.get(baseUrl);
		// click account link
		driver.findElement(By.xpath("//span[text()='Account']/parent::a"))
				.click();
		// click login link
		driver.findElement(By.linkText("Log In")).click();
		// log in
		driver.findElement(By.id("email")).sendKeys(email);
		driver.findElement(By.id("pass")).sendKeys("qwerty1@");
		driver.findElement(By.name("send")).click();
		// click my orders link
		driver.findElement(By.linkText("MY ORDERS")).click();
		//verify ordere status
		String expectedOrderStatus="Pending";
		String actualOrderStatus=driver.findElement(By.xpath("//table[@id='my-orders-table']/tbody/tr[1]/td[@class='status']/em")).getText();
		Assert.assertTrue(expectedOrderStatus.equalsIgnoreCase(actualOrderStatus), "Oder status is not pending"+actualOrderStatus);
		driver.findElement(By.linkText("VIEW ORDER")).click();
		String parentWindow=driver.getWindowHandle();
		driver.findElement(By.linkText("Print Order")).click();
		
		//verify pdf is not working window handle is available
		boolean printOrderLink=false;
		Set<String> childHandles=driver.getWindowHandles();
		for(String childHandle:childHandles) {
			driver.switchTo().window(childHandle);
			String expectedTitle="Print Order #";
			String actualTitle=driver.getTitle();
			if(actualTitle.contains(expectedTitle)) {
				printOrderLink=true;
				System.out.println(actualTitle);
			}
		}
		Assert.assertTrue(printOrderLink==true, "Print Order link ");
	}
	@Test/*(dependsOnMethods = { "tc06" })*/
	public void tc08() {
		email="bu1519498364568@sharklasers.com";
		// load url
		driver.get(baseUrl);
		// click account link
		driver.findElement(By.xpath("//span[text()='Account']/parent::a"))
				.click();
		// click login link
		driver.findElement(By.linkText("Log In")).click();
		// log in
		driver.findElement(By.id("email")).sendKeys(email);
		driver.findElement(By.id("pass")).sendKeys("qwerty1@");
		driver.findElement(By.name("send")).click();
		// click my orders link
		driver.findElement(By.linkText("MY ORDERS")).click();
		//  click on re orders link
		driver.findElement(By.xpath("//table[@id='my-orders-table']/tbody/tr[1]/td//a[text()='Reorder']")).click();
		//quantity
		
		JavascriptExecutor js = (JavascriptExecutor) driver;
		WebElement element = driver.findElement(By.xpath(
				//"//a[text()='LG LCD']/ancestor::div//th[text()='Price']/parent::tr//span"));
				"//td[3]/span/span"));
		js.executeScript("arguments[0].style.display='block'", element);
		
		System.out.println(element.isDisplayed());
		String unitPrice=element.getText().substring(1);
		double  expectedSubTotalPrice=Double.parseDouble(unitPrice.replace(",", ""))*10;
		
		driver.findElement(By.xpath("//form//tbody//td//input[@title='Qty']")).clear();
		driver.findElement(By.xpath("//form//tbody//td//input[@title='Qty']")).sendKeys("10");
		
		driver.findElement(By.xpath("//a[text()='LG LCD']/ancestor::div//button[@title='Update']")).click();
		double updatedSubtotal=Double.parseDouble(driver.findElement(By.xpath(
				"//a[text()='LG LCD']/ancestor::div//td[@class='product-cart-total']//span[@class='price']")).getText().substring(1).replace(",", ""));
		Assert.assertTrue(updatedSubtotal==expectedSubTotalPrice, "sub total didnot match"+updatedSubtotal);
		
		// click proceed to checkout
		
				driver.findElement(By.xpath("//button[@title='Proceed to Checkout']"))
						.click();
				//driver.findElement(By.xpath("//button[@title='Continue']")).click();
				// billing info
				try {
				driver.findElement(By.xpath("//input[@title='Street Address']"))
						.sendKeys("ABC");
				}
				catch(Exception e) {
					Select select = new Select(driver.findElement(By.id("billing-address-select")));
					select.selectByValue("");
					driver.findElement(By.xpath("//input[@title='Street Address']")).clear();
					driver.findElement(By.xpath("//input[@title='Street Address']")).sendKeys("ABC");
				}
				driver.findElement(By.xpath("//input[@title='City']")).clear();
				driver.findElement(By.xpath("//input[@title='City']")).sendKeys(
						"New York");
				Select state = new Select(driver.findElement(By
						.xpath("//select[@title='State/Province']")));
				state.selectByVisibleText("New York");
				// .sendKeys("ABC");
				driver.findElement(By.xpath("//input[@title='Zip']")).clear();
				driver.findElement(By.xpath("//input[@title='Zip']")).sendKeys("542896");
				Select country = new Select(driver.findElement(By
						.xpath("//select[@title='Country']")));
				country.selectByVisibleText("United States");
				driver.findElement(By.xpath("//input[@title='Telephone']")).clear();
				driver.findElement(By.xpath("//input[@title='Telephone']")).sendKeys(
						"12345678");

				// continue in shipping
				driver.findElement(By.xpath("//button[@title='Continue']")).click();
				// continue to shipping
				if(driver.findElement(
						By.xpath("//div[@id='shipping-method-buttons-container']//button")).isDisplayed()) {
					driver.findElement(
							By.xpath("//div[@id='shipping-method-buttons-container']//button")).click();
				}
				//driver.findElement(By.xpath("//button[@title='Continue']")).click();
				// payent slect mo
				driver.findElement(By.xpath("//input[@title='Check / Money order']"))
						.click();
				driver.findElement(
						By.xpath("//div[@id='payment-buttons-container']//button")).click();
				// click place order
				driver.findElement(By.xpath("//button[@title='Place Order']")).click();
				// get order number
				String expectedOrderMsg = "Your order has been received.";
				String actualOrderMsg = driver.findElement(By.xpath("//h1")).getText();
				Assert.assertTrue(expectedOrderMsg.equalsIgnoreCase(actualOrderMsg),
						"Order success page not found");
				String orderNum = driver.findElement(
						By.xpath("//p[contains(text(),'Your order')]//a")).getText();
				System.out.println(orderNum);
		
	}

	@AfterClass
	public void end() {
		System.out.println("inside end");
		driver.quit();
	}
}
