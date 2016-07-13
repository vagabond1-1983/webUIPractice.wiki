首先存cookies : driver.manage().getCookies()
package com.webdriver.test;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;
import java.util.concurrent.TimeUnit;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

public class GetCookesTest {
	WebDriver driver = new FirefoxDriver();
	@Before
	public void setUp() throws Exception {
		driver.manage().window().maximize();
		driver.get("https://passport.jd.com/new/login.aspx?ReturnUrl=http%3A%2F%2Fwww.jd.com%2F");
		driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
	}

	@After
	public void tearDown() throws Exception {
		driver.quit();
	}

	@Test
	public void test() throws InterruptedException {
		driver.findElement(By.xpath("//*[@id='loginname']")).sendKeys("");
		driver.findElement(By.xpath("//*[@id='nloginpwd']")).sendKeys("");
		driver.findElement(By.xpath("//*[@id='autoLogin']")).click();
		driver.findElement(By.xpath("//*[@id='loginsubmit']")).click();
		File cookFile=new File("jd.cooke.txt");
		try {
			cookFile.delete();
			cookFile.createNewFile();
			FileWriter fileWriter=new FileWriter(cookFile);
			BufferedWriter bufferedWriter=new BufferedWriter(fileWriter);
			for (org.openqa.selenium.Cookie cookie:driver.manage().getCookies()) {
				bufferedWriter.write((cookie.getName())+";"
			    +(cookie.getValue())+";"+(cookie.getDomain())+";"+(cookie.getPath())+";"
				+(cookie.getExpiry())+";"+(cookie.isSecure()));
				bufferedWriter.newLine();
			}
			bufferedWriter.flush();
			bufferedWriter.close();
			fileWriter.close();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

}

其次读cookies: driver.manage().addCookies()
package com.webdriver.test;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileReader;
import java.io.FileWriter;
import java.util.Date;
import java.util.StringTokenizer;
import java.util.concurrent.TimeUnit;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.Cookie;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

public class AddCookesTest {
	WebDriver driver = new FirefoxDriver();

	@Before
	public void setUp() throws Exception {
		driver.manage().window().maximize();
		driver.get("https://passport.jd.com/new/login.aspx?ReturnUrl=http%3A%2F%2Fwww.jd.com%2F");
		driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
	}

	@After
	public void tearDown() throws Exception {
		driver.quit();
	}
	@Test
	public void test() throws InterruptedException {
		try {
			File cookFile = new File("jd.cooke.txt");
			FileReader fr = new FileReader(cookFile);
			BufferedReader br = new BufferedReader(fr);
			String line;
			while((line = br.readLine())!= null){
				StringTokenizer stringTokenizer = new StringTokenizer(line,";");
				while(stringTokenizer.hasMoreTokens()){
					  String name=stringTokenizer.nextToken();
	                    String value=stringTokenizer.nextToken();
	                    String domain=stringTokenizer.nextToken();
	                    String path=stringTokenizer.nextToken();
	                    Date expiry=null;
	                    String dt;
	                    if(!(dt=stringTokenizer.nextToken()).equals(null)){}
	                    boolean isSecure=new Boolean(stringTokenizer.nextToken()).booleanValue();
	                    Cookie ck=new Cookie(name,value,domain,path,expiry,isSecure);
	                    driver.manage().addCookie(ck);
				}
			}
		} catch (Exception e) {
			e.printStackTrace();}
		driver.get("https://www.jd.com");
		Thread.sleep(5000);
	}
}
验证：再次打开www.jd.com时，会直接进入登录后的界面