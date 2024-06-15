# Rent Hub Microservices Architecture.

[User] --\
          \
           [API Gateway]
                |
                V
       +--------------------+
       |    Microservices   |
       +--------------------+
       | UserAuth           |
       | ProfileManager     |
       | UserCoordinator    |
       | InventoryService   |
       | SearchService      |
       | BookingService     |
       | PaymentService     |
       | ReviewService      |
       | NotificationService|
       | ReportingService   |
       | SupportService     |
       | ContentService     |
       | LocationService    |
       | PromoService       |
       | AdminService       |
       | RecommendationService |
       | SecurityService    |
       +--------------------+
                |
                V
       +--------------------+
       |    Databases       |
       +--------------------+
