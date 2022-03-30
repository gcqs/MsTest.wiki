package com;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicReference;

/**
 * @author zhangchun
 * @create 2022-03-29 22:16
 * @description
 */
public class MsTest {

    public static void main(String [] args){
        List<Product> products = new ArrayList<>();
        Product product1 = new Product();
        product1.setName("Mango");
        product1.setNum(10);
        products.add(product1);


        Product product2 = new Product();
        product2.setName("Apple");
        product2.setNum(10);
        products.add(product2);


        Product product3 = new Product();
        product3.setName("Strawberry");
        product3.setNum(1);
        products.add(product3);

        MsTest  msTest = new MsTest();
        double v = msTest.bayShop(products);

        System.out.println(v);//运行结果 270.4

    }


    /**
     * 这里可以写出xml配置，类似这种
     * <xml id="apple">
     *     <proprete name="price">xx</proprete>//价格
     *     <proprete name="discount">xx</proprete>//折扣
     *     ...//属性可以添加
     * <xml/>
     *
     * 或者写在数据库里面，可以方便后面扩展，写出可视化操作配置页面。
     *
     * 这里为了方便阅读用静态变量代替
     */
    public static final int MONGO_PRICE = 20;
    public static final int APPLE_PRICE = 8;
    public static final int STRAWBERRY_PRICE = 13;
    public static final double MONGO_DISCOUNT = 1d;
    public static final double APPLE_DISCOUNT = 1d;
    public static final double STRAWBERRY_DISCOUNT = 0.8d;
    private static final int [] ALL_DISCOUNT = {100,10};

    private static final String  PATH = MsTest.class.getPackage().getName()+".";;

    private static final double INIT_PRICE = 0d;


    public Double bayShop(List<Product> product){
        AtomicReference<Double> allPrice = new AtomicReference<>(INIT_PRICE);
        product.forEach(s->{
            //这里如果通过xml配置或者数据库来读取，就可以直接读取xml或者数据库来获取所以水果的价格和折扣。
            //例如  Dao.getFruitByName(s.getName());
            Fruit fruit = getFruit(s.getName());
            if (fruit != null){
                Double buy = fruit.buy(s.getNum());
                allPrice.updateAndGet(v -> v + buy);
            }
        });

        synchronized (this){
            //这里也可以通过xml配置或者数据库来读取
            Double i1 = allPrice.get();
            Double i = i1 -(i1.intValue() / MsTest.ALL_DISCOUNT[0])* MsTest.ALL_DISCOUNT[1];
            allPrice.set(i);
        }
        return allPrice.get();
    }

    private static Fruit getFruit(String name){
        try {
            Class<?> aClass = Class.forName(MsTest.PATH+name);
            return (Fruit) aClass.newInstance();
        } catch (ClassNotFoundException | InstantiationException | IllegalAccessException e) {
            e.printStackTrace();
        }

        return null;
    }


}

//这里简单的用了一个工厂模式
interface Fruit{
    double buy(int num);
}

class Mango implements Fruit{

    @Override
    public double buy(int num) {
        return MsTest.MONGO_PRICE*num*MsTest.MONGO_DISCOUNT;
    }
}

class Apple implements Fruit{

    @Override
    public double buy(int num) {
        return MsTest.APPLE_PRICE*num*MsTest.APPLE_DISCOUNT;
    }
}

class Strawberry implements Fruit{

    @Override
    public double buy(int num) {
        return MsTest.STRAWBERRY_PRICE*num*MsTest.STRAWBERRY_DISCOUNT;
    }
}


class Product{
    private String name;
    private int num;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getNum() {
        return num;
    }

    public void setNum(int num) {
        this.num = num;
    }
}
