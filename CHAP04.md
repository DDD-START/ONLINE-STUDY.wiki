1. Article
- test: JpaArticleRepositoryIntTest
- entity: 
	- Article
		- ArticleContent
- jpa:
	- @SecondaryTable

	- @AttributeOverrides
		- @AttributeOverride
	- @Embedded
	
	- @Embeddable


- query:
	SELECT * FROM shop.article;
	SELECT * FROM shop.article_content;

=========================================

2. Product
- test: JpaProductRepositoryIntTest
- entity:
	- Product
		- CategoryId
		- Image
			- ExternalImage
			- InternalImage

- jpa:
	- @EmbeddedId
	
	- @ElementCollection
    - @CollectionTable

    - @Convert

    - @OrderColumn

    - @Inheritance
	- @DiscriminatorValue
		- @DiscriminatorValue

- query:
	SELECT * FROM shop.product;
	SELECT * FROM shop.category;
	SELECT * FROM shop.image;

=========================================

3. Order
- test: JpaOrderRepositoryIntTest
- entity:
	- Order
		- OrderNo
		- Orderer
		- Money
		- ShippingInfo
			- Address
			- Receiver
- jpa:
	- @EmbeddedId
	- @Embeddable

	- @ElementCollection
	- @CollectionTable

- query:
	SELECT * FROM shop.purchase_order;
	SELECT * FROM shop.order_line;