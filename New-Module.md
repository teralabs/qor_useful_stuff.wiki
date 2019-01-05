This is an example module for promotions


	package promotion

	import (
		"fmt"

		"github.com/qor_promotion"

		"github.com/qor/admin"
		"github.com/qor/qor-example/config/application"
	)

	// New new home app
	func New(config *Config) *App {
		return &App{Config: config}
	}

	// App home app
	type App struct {
		Config *Config
	}

	// Config home config struct
	type Config struct {
	}

	// ConfigureApplication configure application
	func (app App) ConfigureApplication(application *application.Application) {
		app.ConfigureAdmin(application.Admin)
		fmt.Println("Promotion enabled...")
	}

	// ConfigureAdmin setup promotion
	func (App) ConfigureAdmin(Admin *admin.Admin) {
		Admin.AddMenu(&admin.Menu{Name: "Promotion Management", Priority: 9})
		// Benefits Definations
		discountRateArgument := Admin.NewResource(&struct {
			Percentage uint
		}{})
		discountRateArgument.Meta(&admin.Meta{Name: "Percentage", Label: "Percentage (e.g enter 10 for a 10% discount)"})
		promotion.RegisterBenefitHandler(promotion.BenefitHandler{
			Name:     "Discount Rate",
			Resource: discountRateArgument,
		})

		// Auto migrations
		promotion.AutoMigrate(db.DB)

		// Add Promotions to Admin
		Admin.AddResource(&promotion.Discount{}, &admin.Config{Name: "Promotions", Menu: []string{"Site Management"}, Priority: 3})
	}
